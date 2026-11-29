# RaizeAuth

Authentication for Mettle apps and raize: Argon2id password hashing, login with lockout counters, and credential and token stores that you supply. It needs the crypto library (Cryptex) next to raize_web.

Add it in `mbuild.mettle`:

```mettle
fn deps() {
  mb_dep_path("raize_auth", "../raize_web/libs/auth");
}
```

```mettle
import "std/io";
import "raize_auth/auth";

fn main() -> int32 {
  if (!ra_password_ok("correct horse battery staple")) { return 1; }
  println("password accepted");
  return 0;
}
```

The API reference is [docs/api.md](docs/api.md).

## License

Apache-2.0. See [LICENSE](LICENSE).
