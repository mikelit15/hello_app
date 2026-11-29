# Phoenix Tutorial hello app

Binh Tran's first Phoenix Tutorial application gives learners three controller actions and one public URL to experiment with. Opening the home page displays `Goodbye!`. The example shows how changing the action named in a route changes what a visitor sees.

![The browser shows Goodbye! in the top-left corner.](docs/screenshots/home.png)

## What happens at the home page

Phoenix matches `GET /` to `PageController.goodbye/2`. That Elixir function calls `html/2` to send the word straight to the browser. In the same module, `hello/2` sends `¡Chao!` and `home/2` renders the generated welcome template. To try the other greeting locally, change the home route's action from `:goodbye` to `:hello` and reload the same URL. [Router](lib/hello_app_web/router.ex) · [Page controller](lib/hello_app_web/controllers/page_controller.ex)

The existing controller test requests `/` and checks for the generated welcome text. It fails against the current `goodbye/2` route. [Controller test](test/hello_app_web/controllers/page_controller_test.exs)

## Compare the three actions

| Action at `/` | What Phoenix sends | Where to change the output |
| --- | --- | --- |
| `:goodbye` (current route) | The literal text `Goodbye!` as an HTML response | The string passed to `html/2` |
| `:hello` | The literal text `¡Chao!` as an HTML response | The other greeting in the controller |
| `:home` | The rendered Phoenix welcome page | [The HEEx home template](lib/hello_app_web/controllers/page_html/home.html.heex) |

These are action names inside one controller. Typing `/hello` in the browser does not select the `hello/2` action. The router must first match the requested method and path. None of the three actions stores a visit or reads a greeting from the database.

## Trace the failing welcome-page test

Run `mix test test/hello_app_web/controllers/page_controller_test.exs` from the project root. The test makes the same `GET /` as the browser and calls `html_response(conn, 200)`. The response meets the status check. The assertion then looks for the words `Peace of mind from prototype to production` in a body that contains only `Goodbye!`.

You can use that test to try either version of the exercise. To keep the farewell, change the expected body in a local copy to `Goodbye!` and repeat the test. To test the generated home page, keep the original assertion and route `/` to `:home`. Both experiments use the same request, so the difference is visible in the response itself.

## Run locally

Use Elixir 1.19.1 and Erlang/OTP 28. The buildpack file's Erlang entry is `16.1.1`. Start PostgreSQL with a role that can create `hello_app_dev`, then run `mix setup` and `mix phx.server` from the repository root. [Buildpack configuration](elixir_buildpack.config) · [Database settings](config/dev.exs) · [Open the home page](http://localhost:4000/)
