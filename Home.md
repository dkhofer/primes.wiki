Welcome to the primes wiki!

### Setup

Add this as a dependency to your shard.yml file and run `shards install`:

```
  primes:
    github: dkhofer/primes
    branch: master
```

Then just add `require "primes"` to any file that needs to use it.  Then you can do things like:

```
57.prime?
720.factorization
```

### Factorization timings

Done on my laptop.

```
2^67 - 1 = 147573952589676412927:
[[193707721, 1], [761838257287, 1]]
14.74 seconds

2^256 + 1 = 115792089237316195423570985008687907853269984665640564039457584007913129639937:
[[1238926361552897, 1], [93461639715357977769163558199606896584051237541638188580280321, 1]]
40.27 seconds
```

### Factoring algorithm

Details here: https://github.com/dkhofer/primes/wiki/Factorization-algorithm

### TODO

Implement the following factorization algorithms:
* Williams's P + 1 method
* The elliptic curve method
* Quadratic sieve

Pull requests and bug reports welcome!