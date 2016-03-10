## Port Forwards

| Host      | HostPort | Guest      | GuestPort |
|-----------|----------|------------|-----------|
| 127.0.0.1 | 1935     | <whatever> | 1935      |
| 127.0.0.1 | 3000     | <whatever> | 3000      |
| 127.0.0.1 | 3001     | <whatever> | 3001      |
| 127.0.0.1 | 9292     | <whatever> | 9292      |

## Rails and Rackup Binds

Make them bind to `0.0.0.0` instead of `localhost` or `127.0.0.1`.

* `rails s -b 0.0.0.0`
* `rackup faye.ru -E production --host 0.0.0.0`


