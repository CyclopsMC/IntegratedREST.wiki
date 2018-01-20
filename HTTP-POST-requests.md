HTTP Proxy blocks are accessible via HTTP and allow HTTP POST requests to update their value. _(HTTP Proxies confirm to the [Linked Data Notifications](https://www.w3.org/TR/ldn/) specification)_

A certain value type must be selected in the HTTP Proxy, and only requests of that type will be accepted.

This document describes the POST requests for all possible value types.
For the examples, we will use the [curl](https://curl.haxx.se/docs/manpage.html) command, which is installed by default on most UNIX systems.

The following examples assume a HTTP Proxy with ID 7 to exist (`http://localhost:3000/networkElement/integrateddynamics/http/7`)

## Boolean

```
curl -X POST -d '{ "value": true }' http://localhost:3000/networkElement/integrateddynamics/http/7
```

## String

```
curl -X POST -d '{ "value": "This is a string" }' http://localhost:3000/networkElement/integrateddynamics/http/7
```

## Double

```
curl -X POST -d '{ "value": { "@type": "http://www.w3.org/2001/XMLSchema#decimal", "@value": "123.5" } }' http://localhost:3000/networkElement/integrateddynamics/http/7
```

## Item

```

```

## Operator

```

```

## NBT

```

```

## Any

```

```

## Fluid

```

```

## Integer

```

```

## List

```

```

## Block

```

```

## Long
```

```
