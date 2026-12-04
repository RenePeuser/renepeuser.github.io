---
title: A test client for your API tests — write each call once, reuse it everywhere
date: 2026-12-04
authors: rene
tags: [testing, aspnetcore, dotnet]
excerpt: The same "create a customer" call written out by hand in two hundred test files, a route change that touches all of them, and a forty-line test whose actual point is hidden in line thirty-eight. How a small test client that mirrors your API keeps setup calls in one place, makes long test flows readable and turns "how do I call this again?" into IntelliSense. Works for web APIs, libraries, CLIs and message-based systems alike.
---


I once counted how often one integration test suite created a customer. It was a bit over two
hundred times. Two hundred `AssertPostAsync("api/v1/customers", ...)` calls, each with its own
request file, its own expected file and its own list of placeholder values. Then the route got a
version segment, and the pull request that fixed the tests was longer than the feature.

The same suite had a test for the order cancellation flow that was forty lines long. Thirty-five of
them created a customer, two products, an order and a shipment. The line that actually cancelled the
order and checked the result was line thirty-eight. Reviewers scrolled past it.

And that suite already used a test SDK. Every call was a single line with
[AspNetCore.Simple.MsTest.Sdk](/blog/2026-mstest-sdk-api-tests-in-one-line/): send the request,
compare the full response against an expected file, done. One line per call is great. One line per
call, copied two hundred times, is still two hundred places to change.

Both problems come from the same habit: **every test talks to the endpoints directly**. This post is
about the small layer I put between the tests and the endpoints, which I call a **test client**.

## The problem: every test is its own API client

A typical test that needs some data first looks like this:

```csharp
[TestMethod]
public async Task Cancel_order_releases_reserved_stock()
{
    var customer = await Client.AssertPostAsync<CreateCustomerResponse>("api/v1/customers",
                                                                        "Create_Customer.json",
                                                                        "Create_Customer.json",
                                                                        [("$Name$", TestTag)]);

    var product = await Client.AssertPostAsync<CreateProductResponse>("api/v1/products",
                                                                      "Create_Product.json",
                                                                      "Create_Product.json",
                                                                      [
                                                                          ("$Sku$", $"{TestTag}-1"),
                                                                          ("$Name$", TestTag),
                                                                          ("$Stock$", 10)
                                                                      ]);

    var order = await Client.AssertPostAsync<CreateOrderResponse>("api/v1/orders",
                                                                  "Create_Order.json",
                                                                  "Create_Order.json",
                                                                  [
                                                                      ("$CustomerId$", customer.Customer.Id),
                                                                      ("$ProductId$", product.Product.Id),
                                                                      ("$Quantity$", 3),
                                                                      ("$Reference$", TestTag)
                                                                  ]);

    // ... and finally, the thing this test is about
    await Client.AssertPostAsync<CancelOrderResponse>($"api/v1/orders/{order.Order.Id}/cancel",
                                                      "Cancelled_Order.json",
                                                      [("$Reference$", TestTag)]);

    await Client.AssertGetAsync<GetProductResponse>($"api/v1/products/{product.Product.Id}",
                                                    "Product_With_Full_Stock.json",
                                                    [("$Sku$", $"{TestTag}-1"), ("$Name$", TestTag)]);
}
```

:::note[What are AssertPostAsync and AssertGetAsync?]
All samples in this post use my open-source test SDK
[AspNetCore.Simple.MsTest.Sdk](https://github.com/RenePeuser/AspNetCore.Simple.MsTest.Sdk)
([NuGet](https://www.nuget.org/packages/AspNetCore.Simple.MsTest.Sdk/)). One call sends the request,
checks the status code and compares the full response against an expected JSON file, with `$Placeholder$`
values filled in. If you haven't seen it yet, these posts explain it:

- [API integration tests in one line](/blog/2026-mstest-sdk-api-tests-in-one-line/): the classic
  `Assert…Async` API used here
- [Test failures that explain themselves](/blog/2026-mstest-sdk-failures-that-explain-themselves/):
  diffs, `curl` output and contract checks
- [A fluent API the compiler guards](/blog/2026-mstest-sdk-fluent-api-and-analyzers/): the fluent
  `AssertPost(...).Accepts(...).Produces<T>(...)` chain further down
- [Compared with hand-written WebApplicationFactory tests](/blog/2026-mstest-sdk-vs-hand-written-tests/)

The test client pattern itself doesn't depend on it. Any assertion library works.
:::

Every single call is checked, every response is compared in full. Still:

- **The signature of every endpoint is repeated in every test.** Route, request file, response type,
  placeholder names. A change to any of them is a search-and-replace across the suite.
- **The intent drowns in plumbing.** The test is called "cancel releases stock", but most of the
  code is about creating a customer.
- **The placeholder lists are copy-paste magnets.** `("$Reference$", TestTag)` is in every call, and
  the one test where somebody forgot it leaves data behind that no cleanup finds.
- **Nobody knows what already exists.** Somebody wrote a perfectly good "create an order with two
  lines" helper in a test class a year ago. It's `private`, so the next person writes it again.

## The pattern: a test client that mirrors the API

The test client is a set of plain classes that wrap the calls tests make over and over. Its shape
follows the API itself, so finding a call works the way you'd guess: resource, version, action.

```csharp
var customer = await TestClient.Customers.V1.CreateAsync(TestTag);
var product  = await TestClient.Products.V1.CreateAsync(TestTag, stock: 10);
var order    = await TestClient.Orders.V1.CreateAsync(TestTag, customer, (product, 3));
```

```mermaid
flowchart LR
    T[Test method] --> R[TestClient]
    R --> C[Customers]
    R --> P[Products]
    R --> O[Orders]
    C --> C1[V1]
    P --> P1[V1]
    O --> O1[V1]
    O1 -- reuses --> P1
    C1 & P1 & O1 --> H[Test SDK<br/>AssertPostAsync, AssertGetAsync, ...]
    H --> API[(API under test)]
```

Three layers, each with one job:

1. **The root `TestClient`** is the entry point. It holds one property per resource, plus a few
   operations that span all of them, such as cleanup.
2. **A resource client** (`OrdersClient`) only groups the versions: `V1`, later `V2`. When the API
   gets a second version, the tests for it get a second class instead of overloads with a version
   parameter.
3. **A versioned client** (`OrdersV1`) holds the actual calls. Each method has a name from the
   domain, takes the few values that matter, and returns a typed object.

### A versioned client

```csharp
internal sealed class OrdersV1(HttpClient httpClient, ProductsV1 products)
{
    private const string Route = "api/v1/orders";

    /// <summary>Creates an order and asserts the full response against an expected file.</summary>
    internal async Task<Order> CreateAsync(string testTag,
                                           Customer customer,
                                           params (Product Product, int Quantity)[] lines)
    {
        var request = new CreateOrderRequest
        {
            CustomerId = customer.Id,
            Lines      = [.. lines.Select(l => new OrderLineRequest(l.Product.Id, l.Quantity))],
            Reference  = testTag
        };

        var response = await httpClient.AssertPostAsync<CreateOrderResponse>(Route,
                                                                             request,
                                                                             "Created_Order.json",
                                                                             IgnoreGeneratedValues,
                                                                             [
                                                                                 ("$Reference$", testTag),
                                                                                 ("$CustomerId$", customer.Id),
                                                                                 ("$LineCount$", lines.Length)
                                                                             ]);
        return response.Order;
    }

    /// <summary>Same call, without the snapshot: for tests that are about the error case.</summary>
    internal Task<HttpResponseMessage> CreateWithoutAssertAsync(CreateOrderRequest request)
        => httpClient.PostAsJsonAsync(Route, request);

    /// <summary>A domain shortcut: an order with one line of a fresh product.</summary>
    internal async Task<Order> CreateWithNewProductAsync(string testTag, Customer customer, int quantity = 1)
    {
        var product = await products.CreateAsync(testTag, stock: quantity * 10);
        return await CreateAsync(testTag, customer, (product, quantity));
    }

    internal async Task<Order> CancelAsync(Order order)
    {
        var response = await httpClient.AssertPostAsync<CancelOrderResponse>($"{Route}/{order.Id}/cancel",
                                                                             "Cancelled_Order.json",
                                                                             [("$Reference$", order.Reference)]);
        return response.Order;
    }

    internal async Task AssertStatusAsync(Order order, OrderStatus expected)
    {
        var current = await httpClient.AssertGetAsync<GetOrderResponse>($"{Route}/{order.Id}");
        Assert.AreEqual(expected, current.Order.Status, $"Order {order.Id} has the wrong status.");
    }

    internal Task DeleteAllAsync(string testTag)
        => httpClient.AssertDeleteAsync($"{Route}?reference={testTag}");

    private static IEnumerable<Difference> IgnoreGeneratedValues(ImmutableList<Difference> differences)
        => differences.Where(d => !d.MemberPath.EndsWith(".Id") && !d.MemberPath.EndsWith(".CreatedAt"));
}
```

The assertions come from the test SDK
([how `AssertPostAsync` works](/blog/2026-mstest-sdk-api-tests-in-one-line/)): `AssertPostAsync<T>` sends the request, compares the full
response against the expected file with the placeholders filled in, and returns the typed response.
The test client adds what the SDK can't know: **which** request and expected file belong to "create
an order", which placeholders it needs, and which generated values to ignore. That knowledge now
lives in one method instead of two hundred tests.

### The same client with the fluent API

If you prefer the SDK's [fluent API](/blog/2026-mstest-sdk-fluent-api-and-analyzers/), the test client
looks almost the same, and it reads even closer to the endpoint definition:

```csharp
internal Task<CreateOrderResponse> CreateAsync(string testTag,
                                               Customer customer,
                                               params (Product Product, int Quantity)[] lines)
{
    return httpClient.AssertPost(Route)
                     .Accepts(new CreateOrderRequest
                     {
                         CustomerId = customer.Id,
                         Lines      = [.. lines.Select(l => new OrderLineRequest(l.Product.Id, l.Quantity))],
                         Reference  = testTag
                     })
                     .WithParameters(("Reference", testTag), ("CustomerId", customer.Id))
                     .Produces<CreateOrderResponse>(HttpStatusCode.Created)
                     .ExpectedResponseFromEmbeddedJson("Created_Order.json")
                     .IgnoreProperty(r => r.Order.Id)
                     .IgnoreProperty(r => r.Order.CreatedAt)
                     .ExecuteAsync();
}
```

`IgnoreProperty(r => r.Order.Id)` replaces the hand-written `IgnoreGeneratedValues` filter and is
type-safe, and the expected status code is visible right in the method.

The two fit together in a second way. The test client can stop one step **before** `ExecuteAsync()`
and return the configured chain. The test then adds what's special about its case and runs it:

```csharp
// In the test client: everything every caller needs, nothing executed yet.
internal IHttpComparisonConfiguring<GetOrderResponse> Get(Order order, string expectedFile)
    => httpClient.AssertGet($"{Route}/{order.Id}")
                 .Produces<GetOrderResponse>(HttpStatusCode.OK)
                 .ExpectedResponseFromEmbeddedJson(expectedFile)
                 .IgnoreProperty(r => r.Order.Id);

// In the test: the special case, then the terminal.
await TestClient.Orders.V1.Get(order, "Order_After_Refund.json")
                .IgnoreProperty(r => r.Order.RefundedAt)
                .ExecuteAsync();
```

That's also how the SDK's own guidance puts it: if you build chains in helpers, return them and await
at the call site. The analyzer that reports a chain without `ExecuteAsync()` then still checks the
test, because the terminal is written where the chain ends.

A few conventions carry most of the value:

- **Methods return the created object, not the response.** That's what makes flows chainable: the
  `Order` from one call is the input for the next.
- **The name says whether it asserts.** `CreateAsync` checks the status and the body, and fails right
  there with a readable message if the setup is broken. `CreateWithoutAssertAsync` hands the raw
  response back for the tests that are *about* the error case. `Assert...Async` methods are checks,
  never setup.
- **Parameters are what the test cares about.** The test tag, the customer, the lines. Everything
  else (IDs, default values, the reference used for cleanup) is filled in by the client.
- **Clients may use each other.** `OrdersV1` gets `ProductsV1` injected, so the "order with a fresh
  product" shortcut doesn't duplicate the product call.

### The root client

```csharp
internal sealed record TestClient(CustomersClient Customers,
                                  ProductsClient Products,
                                  OrdersClient Orders,
                                  ShipmentsClient Shipments,
                                  ReturnsClient Returns,
                                  HttpClient Http)
{
    /// <summary>Deletes everything a test created, in an order the API accepts.</summary>
    internal async Task DeleteAllAsync(string testTag)
    {
        // 1. Things that block other deletes go first.
        await Returns.V1.DeleteAllAsync(testTag);
        await Shipments.V1.DeleteAllAsync(testTag);
        await Orders.V1.DeleteAllAsync(testTag);

        // 2. Independent of each other.
        await Task.WhenAll(Customers.V1.DeleteAllAsync(testTag),
                           Products.V1.DeleteAllAsync(testTag));
    }
}
```

The root is the right place for the operations that don't belong to one resource. Cleanup is the
obvious one: the knowledge "shipments have to go before orders" is written down exactly once, and
every test class calls `TestClient.DeleteAllAsync(TestTag)` in its cleanup.

The base class creates the client once per test run, next to the `HttpClient`
([the base class post](/blog/2026-api-integration-test-base-class/) has the details):

```csharp
[AssemblyInitialize]
public static void StartApi(TestContext _)
{
    _factory = new WebApplicationFactory<Program>();
    Client   = _factory.CreateClient();

    TestClient = TestClientFactory.Create(Client);
}
```

## The same test, with a test client

```csharp
[TestMethod]
public async Task Cancel_order_releases_reserved_stock()
{
    // Arrange
    var customer = await TestClient.Customers.V1.CreateAsync(TestTag);
    var product  = await TestClient.Products.V1.CreateAsync(TestTag, stock: 10);
    var order    = await TestClient.Orders.V1.CreateAsync(TestTag, customer, (product, 3));

    // Act
    await TestClient.Orders.V1.CancelAsync(order);

    // Assert
    await TestClient.Products.V1.AssertStockAsync(product, expected: 10);
}

[TestCleanup]
public Task CleanupAsync() => TestClient.DeleteAllAsync(TestTag);
```

Six lines, and each one reads like a sentence from the ticket. The route of the cancel endpoint,
the shape of the order payload and the expected-file name all live in one class. When the route
changes, one line changes.

The bigger win shows up in **long flows**. Tests for a checkout, a returns process or a data
migration often need ten or fifteen steps. With raw HTTP they're unreadable. With a test client they
look like the process description:

```csharp
var order    = await TestClient.Orders.V1.CreateWithNewProductAsync(TestTag, customer, quantity: 2);
var shipment = await TestClient.Shipments.V1.ShipAsync(order);
await TestClient.Shipments.V1.MarkDeliveredAsync(shipment);

var returned = await TestClient.Returns.V1.RequestAsync(order, reason: "damaged");
await TestClient.Returns.V1.ApproveAsync(returned);

await TestClient.Orders.V1.AssertStatusAsync(order, OrderStatus.Refunded);
```

And **IntelliSense becomes the documentation**. Type `TestClient.Shipments.V1.` and you see every
setup step that already exists. That's the "nobody knows the helper exists" problem solved by
putting helpers where people already look.

## Keep the snapshot files next to the test

The test SDK compares against expected JSON files, and that brings a detail worth getting right: the
expected file usually belongs to the **test**, not to the test client. A shared `Created_Order.json`
works for setup calls. For the call a test is actually about, each test wants its own file next to
its own source.

The SDK finds the file through caller info attributes (more on snapshots and `writeResponse` in
[test failures that explain themselves](/blog/2026-mstest-sdk-failures-that-explain-themselves/)): when a test calls `AssertGetAsync` directly,
the compiler fills in the test's file path. Once the call moves into the test client, that path
would be the test client's. So the test client takes the caller info itself and hands it on:

```csharp
internal async Task<Order> GetAsync(Order order,
                                    string expectedResult,
                                    bool writeResponse = false,
                                    [CallerArgumentExpression(nameof(expectedResult))]
                                    string expectedResultParameterName = "",
                                    [CallerFilePath] string callerFilePath = "",
                                    params (string Key, object? Value)[] parameters)
{
    var response = await httpClient.AssertGetAsync<GetOrderResponse>($"{Route}/{order.Id}",
                                                                     expectedResult,
                                                                     parameters,
                                                                     writeResponse,
                                                                     expectedResultParameterName: expectedResultParameterName,
                                                                     callerFilePath: callerFilePath);
    return response.Order;
}
```

`callerFilePath` is now the path of the *test* file, because that's where the call is written, and
the SDK resolves `expectedResult` relative to it. A test calls
`TestClient.Orders.V1.GetAsync(order, "Order_After_Refund.json")` and the file sits right beside the
test. `[CallerArgumentExpression]` passes on the expression the test wrote, so a failure message
names the expected file the way the test spelled it. `writeResponse: true` records the actual
response as the new snapshot, the same switch the SDK offers for direct calls.

## Not just for web APIs

Everything so far used HTTP, because that's where I've used the pattern most. But nothing in it is
about HTTP. The idea is: **whatever your tests call over and over gets a named, typed method in one
place, grouped the way the system under test is grouped.** That works for any kind of API:

| System under test | What the test client wraps | Example call |
|---|---|---|
| REST / minimal API | `HttpClient` + response assertions | `TestClient.Orders.V1.CreateAsync(...)` |
| gRPC service | The generated gRPC client + status checks | `TestClient.Orders.CreateAsync(...)` |
| GraphQL | Query and mutation documents + error checks | `TestClient.Orders.PlaceAsync(...)` |
| A class library / SDK | The public API of the library, plus the setup objects it needs | `TestClient.Pricing.CalculateFor(cart)` |
| A message-based service | Publishing a command and waiting for the resulting event | `TestClient.Orders.PlaceAndWaitForConfirmationAsync(...)` |
| A CLI tool | Starting the process with arguments and parsing the output | `TestClient.Cli.RunExportAsync(folder)` |
| A UI (end-to-end) | Page interactions, better known there as *page objects* | `TestClient.Checkout.PayWithCardAsync(...)` |

The last row is a good sign that the idea is sound: UI testing arrived at the same thing a long time
ago and called it the page object pattern. Great minds, as they say. Whether it's a page, an
endpoint or a message, the test should describe *what* happens, and one shared place should know
*how* to make it happen.

The conventions carry over unchanged: return typed results so steps chain, say in the name whether a
call asserts, keep a raw path for the tests that are about the transport itself, and put cleanup
that spans everything on the root.

## Not the same thing as your generated API client

If the API ships a generated client (NSwag, Kiota, your own generator), it's tempting to use that in
the tests and skip the test client. I'd keep them separate, and in one codebase there was a big
comment at the top of the test client saying exactly that.

The two have different jobs:

| | Generated API client | Test client |
|---|---|---|
| Audience | Consumers of the API | The test suite |
| Asserts status and body | ❌ | ✅ |
| Compares against expected files | ❌ | ✅ |
| Can send invalid payloads on purpose | ⚠️ usually not, the types don't allow it | ✅ via the `WithoutAssert` variants |
| Test-only shortcuts (seed data, cleanup by tag, combined flows) | ❌ | ✅ |
| Changes when the API changes | ✅ regenerated | ✅ one place to fix |

The generated client can sit **under** the test client: `OrdersV1.CreateAsync` calls
`apiClient.CreateOrderAsync` to build or send the request, and the snapshot comparison stays with the
test SDK. Then a breaking change in the contract fails the build of the test project instead of a
test run, which is a nice extra. The test client on top still owns the assertions and the shortcuts.

## A lesson from production: the factory that grew up

In one codebase, the test client started the way most of them do: two resources, a factory with a
handful of `new` calls, and a root record with three properties. Nobody planned more than that.

A few years later the API had grown to dozens of resources, many of them with their own
sub-resources. The test client had grown with it, to well over a hundred client classes and
several thousand calls from about a thousand test files. That part was a success. Tests read like
flows, and new team members found the setup calls through IntelliSense.

The factory was the part that didn't age well. It had become one method of roughly a hundred and
fifty lines of nested constructors, with more than twenty parameters, because every new client
needed some other client, a JSON options instance or a mock passed through. Right at the top was a
comment from one of the developers: *"We need DI urgently. One or two classes at the beginning were
fine, now it's escalating."* Everyone agreed with it, and nobody had the afternoon to fix it.

There was a second, quieter effect. The test client had a `ShipAsync` helper that created a
shipment and moved it to "dispatched" in one call. Some tests still did those two calls by hand,
with twenty lines of placeholder parameters each, because they were written before the helper
existed or by someone who didn't look. A test client only helps if people use it.

Two takeaways from that:

- **Wire the test client with the container from day one.** It costs nothing at three classes and
  saves the rewrite at a hundred.
- **Make the raw path the exception.** Tests that talk HTTP directly should be the ones that test
  HTTP details, and the rest should go through the client.

## Wiring it with dependency injection

The test host already has a service provider. Registering the test clients there removes the big
factory entirely. I don't do that with one central method, though. **Every client brings its own
registration extension**, right next to the class, the same way the features of the API itself
register their services. The registrations form a call tree that has the same shape as the test
client:

```mermaid
flowchart LR
    R["AddTestClient()"] --> C["AddCustomersClient()"]
    R --> P["AddProductsClient()"]
    R --> O["AddOrdersClient()"]
    C --> C1["AddCustomersV1()"]
    P --> P1["AddProductsV1()"]
    O --> O1["AddOrdersV1()"]
    O1 -- "depends on" --> P1
```

The leaf registers the versioned client and everything *it* needs:

```csharp
// TestClients/Orders/V1/OrdersV1Registration.cs
internal static class OrdersV1Registration
{
    internal static IServiceCollection AddOrdersV1(this IServiceCollection services)
    {
        // OrdersV1 uses ProductsV1 for its shortcuts, so it registers it. TryAdd keeps that idempotent.
        services.AddProductsV1();

        services.TryAddSingleton<OrdersV1>();

        return services;
    }
}
```

One level up, the resource client registers itself and its versions:

```csharp
// TestClients/Orders/OrdersClientRegistration.cs
internal static class OrdersClientRegistration
{
    internal static IServiceCollection AddOrdersClient(this IServiceCollection services)
    {
        services.AddOrdersV1();
        // services.AddOrdersV2();   // the day the API gets a second version

        services.TryAddSingleton<OrdersClient>();

        return services;
    }
}
```

And the root only calls the resource registrations:

```csharp
// TestClients/TestClientRegistration.cs
internal static class TestClientRegistration
{
    internal static IServiceCollection AddTestClient(this IServiceCollection services, HttpClient httpClient)
    {
        services.TryAddSingleton(httpClient);

        services.AddCustomersClient()
                .AddProductsClient()
                .AddOrdersClient()
                .AddShipmentsClient()
                .AddReturnsClient();

        services.TryAddSingleton<TestClient>();

        return services;
    }
}
```

```csharp
var services = new ServiceCollection().AddTestClient(Client);
TestClient   = services.BuildServiceProvider().GetRequiredService<TestClient>();
```

Why a tree of small extensions instead of one method or assembly scanning?

- **Dependencies are visible where they're used.** `AddOrdersV1` says "I need `ProductsV1`" in its
  own file. Nobody has to know that from a central list, and nobody has to get the order right: the
  container sorts it out.
- **`TryAdd` makes shared clients safe.** `ProductsV1` is registered from the products tree and from
  the orders tree, and it still exists exactly once.
- **A new client touches two places:** its own registration file, and one line in its parent. The
  root never grows beyond one line per resource.
- **Everything stays explicit.** Scanning by naming convention works too, but then a class that's
  named slightly wrong silently isn't registered, and you find out with a resolve error at test
  start. With extensions, a missing registration is a missing method call you can see.

It's the same explicit `Add…` extension per feature I use in the application code. The trade-offs
against scanning, Scrutor and source generators are in
[automatic dependency registration](/blog/2026-automatic-dependency-registration/).

## Make it the default

The same trick as in other posts on this blog: a convention the build checks lasts longer than one
in a wiki. A small architecture test keeps route strings inside the test client:

```csharp
[TestMethod]
public void Routes_live_in_the_test_client_only()
{
    var offenders = Directory.EnumerateFiles(TestProjectDirectory, "*.cs", SearchOption.AllDirectories)
        .Where(file => !file.Contains($"{Path.DirectorySeparatorChar}TestClients{Path.DirectorySeparatorChar}"))
        .Where(file => !AllowedRawHttpTests.Contains(Path.GetFileNameWithoutExtension(file)))
        .Where(file => File.ReadAllText(file).Contains("\"api/v"))
        .ToList();

    Assert.IsTrue(offenders.Count == 0,
        $"Use TestClient instead of raw routes in: {string.Join(", ", offenders)}");
}
```

The allow-list is for the tests that really are about HTTP: the
[401 and 403 rows](/blog/2026-api-test-patterns-get-post-delete/), malformed JSON, header handling.
Everything else goes through the client. A Roslyn analyzer can do the same in the IDE, which is the
idea behind [self-defending codebases](/blog/2026-self-defending-codebases/).

## Compared with the alternatives

| | Inline `HttpClient` | Private helpers per test class | Extension methods on `HttpClient` | Test client |
|---|---|---|---|---|
| One place per endpoint signature | ❌ | ❌ one per class | ✅ | ✅ |
| Discoverable via IntelliSense | ❌ | ❌ | ⚠️ one flat list on `HttpClient` | ✅ grouped by resource and version |
| Helpers can use each other | ❌ | ⚠️ inside one class | ⚠️ static, no state | ✅ via constructor |
| Works for complex flows | ❌ | ⚠️ | ⚠️ | ✅ |
| Effort to start | none | none | low | low, more when wired by hand |
| Hides HTTP details you might want to see | ✅ nothing hidden | ⚠️ | ⚠️ | ⚠️ hence the `WithoutAssert` variants |

Extension methods on `HttpClient` are a fair middle ground for a small API, and honestly they're how
most test clients start. Once there are more than a dozen of them, a flat list on `HttpClient` stops
being discoverable, and there's no clean way for one helper to depend on another.

## Pitfalls

**The god client.** If the root `TestClient` grows its own `CreateOrderWithShipmentAndReturnAsync`
methods, it turns into a second, untested application. Keep the root for cross-cutting operations
(cleanup, auth switching, generic runners) and put domain shortcuts on the resource that owns them.

**Shortcuts that hide the point of the test.** A helper that creates, ships and delivers an order in
one call is great for a returns test. It's wrong for a shipping test, because the step under test
disappears into the helper. Rule of thumb: the *act* step of a test is always written out, only the
*arrange* steps use shortcuts.

**Overload explosion.** Three `CreateAsync` overloads are fine. Twelve mean the method is trying to
cover every test's special case. Give the special cases names (`CreateWithoutReferenceAsync`,
`CreateWithNewProductAsync`) or let the test pass a request object.

**Hidden assertions in unexpected places.** If `GetAsync` silently asserts against a file, a test
that only wanted to read a value fails for an unrelated reason. The `Assert` prefix and the
`WithoutAssert` suffix are cheap, and they make it obvious what a call checks.

**State in the client.** The client should be stateless apart from its dependencies. Anything
per-test (the tag, the current user) is a parameter, otherwise tests start influencing each other
the first time someone runs them in parallel.

## Summary

- Repeated setup calls written inline in every test spread each endpoint's signature across the
  whole suite and hide what the test is about.
- A **test client** mirrors the API (`TestClient.Orders.V1.CreateAsync`), returns typed objects so
  flows chain, and asserts setup calls so broken setup fails where it happens.
- The **root client** owns cross-cutting operations like cleanup in dependency order. Domain
  shortcuts live on the resource that owns them.
- Keep it **separate from the generated API client**, or put the generated client underneath.
  Assertions and test-only shortcuts belong to the test client.
- The pattern isn't tied to HTTP. gRPC, GraphQL, libraries, message-based services, CLIs and UIs
  (as page objects) all benefit from the same layer.
- **Wire it with dependency injection from the start**, and use an architecture test so raw routes
  stay the exception.
