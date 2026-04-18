# Development and Build

[Back to Home](./Home.md) | [中文版本](./zh-CN-Development-and-Build.md)

## 1. Development Environment

- JDK: 21
- Build tool: Gradle Wrapper (included in repo)
- Target API: Paper 1.20.6

## 2. Common Build Commands

```bash
./gradlew build
./gradlew shadowJar
./gradlew obfuscatedJar
./gradlew releaseObfuscated
```

Notes:

- `shadowJar`: default runnable plugin jar with runtime dependencies.
- `obfuscatedJar`: obfuscates plugin classes before shading.
- `releaseObfuscated`: emits stable release filename.

## 3. Version Override

Use Gradle properties:

```bash
./gradlew shadowJar -Pver=1.0.6
./gradlew shadowJar -Psnapshot=true
./gradlew shadowJar obfuscatedJar -Pver=1.0.6 -Psnapshot=true
```

## 4. Testing and Quality

### 4.1 Unit Tests

```bash
./gradlew test
```

Current test source: `src/test/java/com/webshopx`

### 4.2 Static Analysis

- Checkstyle
- SpotBugs (with FindSecBugs)

Run:

```bash
./gradlew check
```

## 5. Project Layout

- `src/main/java/com/webshopx`: core business and API
- `src/main/resources/config.yml`: default config
- `src/main/resources/plugin.yml`: plugin metadata and commands
- `src/main/resources/web`: embedded frontend assets
- `src/test/java/com/webshopx`: tests

## 6. Core Entry Points

- bootstrap: `WebShopPlugin`
- HTTP routes: `EmbeddedWebServer`
- schema/migrations: `SchemaManager`
- market domain: `MarketService`
- order domain: `OrderService`
- delivery domain: `DeliveryService`

## 7. Suggested Flow for New API

1. register route in `EmbeddedWebServer`
2. implement transactional logic in service layer
3. add/adjust schema migration in `SchemaManager` if needed
4. add proper authorization checks (player/admin/super admin)
5. update tests and documentation

## 8. Extending Product/Market Algorithms

### Product types

- extend `ProductService.ProductType`
- update order and delivery branches (`OrderService` / `DeliveryService`)
- update admin product validation/upsert handling

### Dynamic pricing/auction algorithms

- extend `MarketAlgorithmRegistry`
- update frontend parameter input/rendering
- add regression tests for pricing evolution and boundaries

## 9. Release Recommendations

1. Validate full flow in staging:
   - login
   - purchase
   - delivery
   - refund
   - market buy and bid
2. verify schema migration against existing production-like data
3. update wiki and change notes before release

## 10. Related Pages

- [Installation and Deployment](./en-US-Installation-and-Deployment.md)
- [Configuration Reference](./en-US-Configuration-Reference.md)
- [API Reference](./en-US-API-Reference.md)
