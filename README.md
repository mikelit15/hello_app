# Phoenix Tutorial hello app

The first application from Binh Tran's Phoenix Tutorial is a controller exercise. Its current home page says `Goodbye!` in plain HTML. Follow a single request through the router to see how Phoenix chooses a controller action.

## Start the server

Install Elixir 1.19.1 with a compatible Erlang/OTP 28 runtime and start PostgreSQL locally. The Elixir version comes from [elixir_buildpack.config](elixir_buildpack.config). Its Erlang entry is `16.1.1`, which is unsuitable as an OTP release number for this Elixir version.

Check the PostgreSQL connection in [config/dev.exs](config/dev.exs). The local role must be able to create the `hello_app_dev` database. Start the app from the repository root.

```sh
mix setup
mix phx.server
```

Accept the Hex and Rebar installation prompts if this is your first Mix project. Open [localhost:4000](http://localhost:4000/) in a browser. You can also check the response body from another terminal.

```sh
curl http://localhost:4000/
```

The expected body is `Goodbye!` with a capital G and an exclamation mark.

![The browser page contains only the greeting Goodbye! in its top-left corner.](docs/screenshots/home.png)

*The complete home page served by the current controller.*

## Follow the route

[The router](lib/hello_app_web/router.ex) maps `GET /` to `PageController.goodbye/2`. In [the controller](lib/hello_app_web/controllers/page_controller.ex), that action calls `html/2` directly. The same controller also defines a `hello/2` action that returns `¡Chao!` and a `home/2` action that renders the generated welcome template. Only `goodbye/2` is wired to the public home page.

The [page controller test](test/hello_app_web/controllers/page_controller_test.exs) expects the original welcome template at `/`. A failure on that assertion reflects the changed route.
