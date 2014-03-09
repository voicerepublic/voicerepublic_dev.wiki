## Search

We are using Postgres native search. This uses the tgrm extension. When using Debian, make sure you have postgres-contrib installed and you should be good.

## Specs

* In _spec/spec_helper.rb_, set your hostname so that you make full use of your RAM (garbage collection shoud be disabled as long as possible).
* Use sqlite3 as your database (instead of Postgres). For specs it's about 40% faster.