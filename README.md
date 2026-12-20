> **Moved:** This repository has moved to [`cleverlang/clever-libs/net/https`](https://github.com/cleverlang/clever-libs/tree/main/net/https) with full git history preserved.
> Development, issues, and multi-platform FFI packages now live there.

# https: TLS 1.3 connections for CleverLang

Client connections over [tls13](https://pkg.cleverlang.org/pkg/tls13), and plain TCP behind the
same API. Most programs want [web](https://pkg.cleverlang.org/pkg/web), the HTTP client built on
this.

```clever
import https.*

var t = tlsConnect(net, rng, b"pkg.cleverlang.org", 443u64, defaultAnchors(), clock.wallNow() / 1000000000u64, 15000u64)
if (!t.ok()) { err.println(t.err.utf8); return 1u8 }
t.send(net, b"GET /v1/health HTTP/1.1\r\nHost: pkg.cleverlang.org\r\nConnection: close\r\n\r\n")
var buf = Bytes.zeros(65536u64)
val n = t.recv(net, buf, 10000u64)      // 0: closed, tlsAgain: timed out, tlsFail: t.err says why
t.close(net)
```

- `tlsConnect` tries each trust anchor in turn. When the server answers `unknown_ca`, it
  reconnects with the next one. An anchor is an issuing CA's certificate or a pinned server
  certificate, in DER form.
- `defaultAnchors()` returns Google Trust Services WE1 and WE2, which cover Cloudflare-fronted
  hosts such as pkg.cleverlang.org.
- `tcpConnect` opens a plain connection with the same `send`/`recv`/`close`.

The cipher suites, key exchange and certificate types are those of tls13: X25519MLKEM768 or
X25519, Ed25519 or ECDSA P-256 server certificates, and one anchor per connection (no chain
building).

## License

clever-https is licensed under the [Apache License 2.0 with LLVM Exceptions](LICENSE) (`Apache-2.0 WITH LLVM-exception`), like the rest of CleverLang. It covers every version of this repository, including commits made before the license file was added. See [NOTICE](NOTICE).
