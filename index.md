Open source by Evil Martians, in production since 2017

# Every message arrives.

AnyCable keeps WebSocket connections open through your deploys and replays what a client missed when it comes back online. Delivery guarantees, ordering and presence, built in.

[Start free on Managed AnyCable](https://plus.anycable.io/) [Self-host Pro](https://anycable.io/#pricing)

Features

## Why AnyCable?

[How we measured: the 2026 benchmark and its open-source repo →](https://anycable.io/compare/nodejs-websocket/)

### Instant

A Go server holds the sockets and fans out every broadcast. Your app publishes over HTTP, Redis or the embedded NATS, then goes back to its own work.

11 msp99

roundtrip at 10K connections on Pro, 3 ms at p50

### Scalable

Connections live outside your app processes, so you scale AnyCable by adding instances. Pro adapts its concurrency to load.

822K

idle connections on one Pro server, where Socket.io stopped at 120K

### Dependable

Each stream keeps its recent history, 100 messages for 5 minutes by default and configurable, so a client that reconnects gets what it missed, in order.

100%

delivered through Wi‑Fi drops, against 85% to 87% for default Socket.io and uWebSockets.js

### Yours

Run it in your cluster under the MIT license, or self-host Pro. Messages never leave your infrastructure. Nothing goes to a third party, which is why healthcare teams run AnyCable for HIPAA-covered data.

No caps

on connections or messages when you self‑host

### What happens when…

1.  #### You deploy your app

    WebSockets inside your app**Every connection drops.** Every client reconnects at once.

    AnyCable**Connections stay open.** The Go server runs apart from your app.

2.  #### A phone loses signal for 30 seconds

    WebSockets inside your app**Messages sent in that window are gone.**

    AnyCable**The client gets what it missed.** It reconnects, restores its session and receives the missed messages from stream history, in order.

3.  #### A WebSocket server restarts

    WebSockets inside your app**Clients reconnect into an empty state.**

    AnyCable**Clients resume where they left off.** Slow drain spreads the reconnects out, and stream history is shared across the cluster. Pro

### Works with your stack

AnyCable runs next to your application. Rails, Laravel and Node.js get native SDKs, and any other backend that can send an HTTP request can broadcast. Hotwire, Turbo Streams and every JavaScript framework work out of the box, and if you already run Redis or NATS, AnyCable can use them. Coming from Pusher or Laravel Reverb? AnyCable speaks the Pusher protocol, so your Echo or pusher-js client stays as it is.

#### Streamed LLM answers resume after a dropped connection

A tab switch or a network blip cuts off a streamed LLM answer. With AnyCable, your backend broadcasts tokens to a stream, and the Go server holds the connection, keeps the history and replays from where the client left off. [Read the Python and FastAPI guide →](https://docs.anycable.io/guides/python)

Example:

```
import { createCable } from "@anycable/web";

const cable = createCable();

// Basic pub/sub interface
let channel = cable.streamFrom("chatty/2025");

channel.on("message", (msg) => {
  // handle notification
});

// join the channel's presence set
channel.presence.join(user.id, { name: user.name })

channel.on("presence", (event) => {
  // handle presence updates
})
```

```
export class ChatChannel extends Channel {
  async speak(handle, params, data) {
    const { message } = data;
    const name = handle.identifiers.username;
    const payload = {
      event: "newMessage",
      name,
      message,
    };

    await broadcastTo(`roomId:${params.id}`, payload);
  }
}
```

```
class ChatChannel < ApplicationCable::Channel
  def speak(data)
    workspace = Workspace.find(params[:workspace_id])
    html = ApplicationController.render(
      partial: "chats/message",
      locals: {message: data["message"], user:}
    )

    broadcast_to(
      workspace,
      action: "newMessage",
      html:,
      author_id: user.id
    )
  end
end
```

```
# FastAPI: stream an LLM answer the client can resume
import base64, hmac, json, os, httpx

SECRET = os.environ["ANYCABLE_SECRET"].encode()
BROADCAST_URL = "http://anycable:8080/_broadcast"

def hmac_hex(message: bytes) -> str:
    return hmac.new(SECRET, message, "sha256").hexdigest()

BROADCAST_KEY = hmac_hex(b"broadcast-cable")

def sign_stream(name: str) -> str:
    raw = json.dumps(name).encode()
    encoded = base64.b64encode(raw).decode()
    return f"{encoded}--{hmac_hex(encoded.encode())}"

async def stream_answer(chat_id: str, prompt: str):
    # Runs apart from the request: a closed tab can't stop it
    auth = {"Authorization": f"Bearer {BROADCAST_KEY}"}
    async with httpx.AsyncClient(headers=auth) as cable:
        async for token in llm.stream(prompt):
            await cable.post(BROADCAST_URL, json={
                "stream": f"chat/{chat_id}",
                "data": json.dumps({"token": token}),
            })

@app.post("/chats/{chat_id}/answer")
async def answer(chat_id: str, q: Ask, bg: BackgroundTasks):
    bg.add_task(stream_answer, chat_id, q.prompt)
    # The browser subscribes with streamFromSigned(); AnyCable
    # replays missed tokens when it reconnects
    return {"stream": sign_stream(f"chat/{chat_id}")}
```

```
// Broadcast from Laravel with the anycable driver
class MessageSent implements ShouldBroadcast
{
    public function __construct(public Message $message) {}

    public function broadcastOn(): array
    {
        return [new PrivateChannel('chat')];
    }

    public function broadcastAs(): string
    {
        return 'message.sent';
    }
}

broadcast(new MessageSent($message));
```

Customers

## Teams that can't afford to drop a message

Healthcare, finance, field service and community platforms run AnyCable in production. Select a company for the details.

[Doximity: 80% of US doctors use Doximity. Its video and voice calls stay connected through Rails deploys. Read the case study](https://evilmartians.com/chronicles/growing-pains-and-a-dose-of-go-real-time-features-for-this-rails-app) [Healthie: 25K+ clinicians message patients over AnyCable Pro, running inside Healthie's own infrastructure. Read the case study](https://blog.anycable.io/p/making-real-time-chat-functionality-healthie-r) [Poll Everywhere: 80%+ of the Fortune 500 run live polls on Poll Everywhere, with results streamed to thousands of people at once. Read the case study](https://blog.anycable.io/p/anycable-everywhere-real-time-visualization)

> “Anytime you restart your application, which happens when you deploy, you're gonna get connection severances. AnyCable allows them to keep that connection open. That Go service stays up, and you can continue shipping your Rails application as normal.”

Ryan Stawarz & Austin Story Engineering at Doximity [On Rails Podcast](https://podcast.rubyonrails.org/2462975/episodes/17653501) ![Doximity](https://anycable.io/images/logos/doximity-wordmark.svg)

Open source

## Built with AnyCable, in the open

-   **Commerce:** community chat and buyer notifications
-   **Frameworks:** Inertia.js live props refresh page data from your broadcasts
-   **Customer support:** live chat and agent presence
-   **Developer education:** test results streamed into the browser
-   **Competitions:** live results for spectators
-   **Space tech:** command and control for satellites
-   **Group chat:** a self-hosted alternative to Slack and Discord

[antiwork/gumroad Ruby · TypeScript ★ 10.3k](https://github.com/antiwork/gumroad) [inertiajs/inertia TypeScript · Vue · Svelte ★ 8.2k](https://inertiajs.com/docs/v3/data-props/live-props#action-cable) [chaskiq/chaskiq TypeScript · Ruby ★ 3.6k](https://github.com/chaskiq/chaskiq) [exercism/website Ruby · TypeScript ★ 552](https://github.com/exercism/website) [thewca/worldcubeassociation.org Ruby · JavaScript · TypeScript ★ 417](https://github.com/thewca/worldcubeassociation.org) [OpenC3/cosmos Ruby · Python ★ 274](https://github.com/OpenC3/cosmos) [sabha-co/sabha Ruby · JavaScript ★ 47](https://github.com/sabha-co/sabha) [Find more on GitHub →](https://github.com/search?q=%22adapter%3A+any_cable%22&type=code)

Pricing

## Start free, pay when you scale

Managed, Pro and open source speak the same protocol, so moving between them takes no code changes.

Step 1

### Start free on Managed AnyCable

We run, upgrade and support AnyCable for you. Nothing to deploy. Runs on AnyCable+, our platform at plus.anycable.io.

-   A cable is one hosted AnyCable server with its own WebSocket URL
-   Built on the AnyCable Pro server
-   Delivery guarantees, presence, JWT auth and signed streams

Free

for 2 cables, up to 2,000 connections each, no SLA.

[Start for free](https://plus.anycable.io/)

Step 2a, on your servers

### Upgrade to on-premise Pro

Self-hosted on your infrastructure, with **half the memory per connection** of open source.

-   Free 2-month trial, no card needed
-   Staging and dev instances are free
-   No metering or connection caps

Everything in open source, plus stream history and presence shared across a Redis cluster, adaptive scaling, slow drain, binary formats, long-polling, Apollo GraphQL, and dedicated Slack support. [Compare with open source](https://anycable.io/#pricing-compare)

Yearly 2 months free Monthly

-   Startup Up to 5 production instances, Slack support, usually within 48h $1,490/yr $149/mo [Start free trial](https://plus.anycable.io/pro)
-   Business Up to 20 production instances, Slack support, usually within 48h $4,900/yr $490/mo [Start free trial](https://plus.anycable.io/pro)
-   Scale 20+ instances, priority support, 48h response target on critical issues from $9,000/yr [Start free trial](https://plus.anycable.io/pro)
-   Enterprise Source access and customization, 48h response target on critical issues Custom [Book a call](https://cal.com/team/evilmartians/exploration?notes=We%27re%20interested%20in%20AnyCable%20Pro%20Enterprise.%20) [or email us](mailto:anycable@evilmartians.com?subject=AnyCable%20Pro%20Enterprise)

Step 2b, or stay managed

### Upgrade to paid Managed tiers

The alternative to Pro: more cables on Managed AnyCable, and still nothing to deploy.

Coming soon

Need more cables today?

[Ask us for a larger quota](mailto:anycable@evilmartians.com?subject=Managed%20AnyCable%20quota)

Step 3

### Bring us in to build your realtime core

The team behind AnyCable builds the custom realtime part of your product with you, from setup and deploys to load testing.

Part of Evil Martians

We build things from voice agents to multiplayer UI, and more.

[Book a call](https://cal.com/team/evilmartians/exploration?notes=We%27re%20interested%20in%20AnyCable%20consulting.%20) [or email us](mailto:anycable@evilmartians.com?subject=AnyCable%20consulting)

At any time

### Downgrade to open source

Run it yourself on Render, Railway, Heroku, Fly, AWS, GCP, or anywhere with Docker or K8s.

Free

MIT license

[Read the docs](https://docs.anycable.io/)

### Open source vs. Pro

|  | Open source | Pro |
| --- | --- | --- |
| Delivery guarantees, presence, JWT auth, signed streams | Yes | Yes |
| Memory per connection | ~34 KB | ~18 KB |
| History and presence across a Redis cluster open source shares history through NATS | No | Yes |
| Adaptive scaling RPC concurrency adjusts to load | No | Yes |
| Slow drain on shutdown | No | Yes |
| Binary message formats | No | Yes |
| Long-polling fallback | No | Yes |
| Apollo GraphQL protocol | No | Yes |
| OCPP for EV chargers | No | Yes |
| Support | GitHub issues | Dedicated Slack |
| License | MIT | [Commercial EULA](https://anycable.io/eula/) |

Full list in the [Pro docs](https://docs.anycable.io/pro).

### Pricing questions

What counts as an instance?

One running AnyCable Pro server process in production. Each replica, container, pod, or VM is a separate instance. Your application, web, and RPC processes don't count.

Do staging and development count?

No. Only environments serving live traffic count. Run as many development, testing, staging, CI, and preview instances as you like.

What if autoscaling takes us past our tier?

Short spikes from autoscaling, rolling deploys, failover, or load tests don't count; tiers follow the peak you run steadily. The server never slows down or shuts off when you go over. If your steady peak grows, move up a tier in the billing portal, prorated for the rest of the period.

What happens when the trial ends?

The 2-month trial needs no card and doesn't turn into a paid subscription on its own. Buy a plan to keep your access; otherwise the license ends with the trial.

Can I cancel Startup or Business?

Yes, any time in the billing portal. The plan runs to the end of the month or year you've paid for and doesn't renew.

How are Scale and Enterprise billed?

By invoice, yearly in advance, under an order form we sign together. They renew automatically each year unless you opt out in the order form, or email us any time before the year ends. An Enterprise source license can also be added on top of any tier.

What are the limits on Managed AnyCable?

Managed AnyCable is free for two cables, each taking up to 2,000 concurrent connections, with no SLA. When you need more, move to self-hosted Pro; its Scale and Enterprise tiers include a 48h response target on critical issues.

[Getting started with Rails](https://docs.anycable.io/rails/getting_started) [Using with Laravel](https://docs.anycable.io/guides/laravel) [Using with JavaScript](https://docs.anycable.io/guides/serverless) [Using with Hotwire](https://docs.anycable.io/guides/hotwire) [Using with FastAPI](https://docs.anycable.io/guides/python) [All docs](https://docs.anycable.io/)

Resources

## Documentation

-   Works with any backend via HTTP API: Node.js, Rails, Laravel, FastAPI.
-   Deploy with Docker, Kubernetes, Heroku, Fly.io, or as a standalone binary.

## Talks & Videos

[Multiplayer Rails: collaborative editing, no Node required JP Camara (Wealthbox) · SF Ruby 2026 Collaborative editing in Rails alone, for people and AI agents side by side, built on AnyCable.](https://sfruby.com/videos?v=kOzesj7HTv4)

[AnyCable v1.4: reliable real-time for all Vladimir Dementyev](https://youtube.com/watch?v=4n1SxfK0Uqg) [Evolution of Real-Time, AnyCable Pro and... me Irina Nazarova · Rocky Mountain Ruby 2024](https://www.youtube.com/watch?v=7WJFTvgnmWA&t=1083s) [Real-time collaboration with AnyCable and Yjs JP Camara (Wealthbox) · SF Ruby 2025](https://www.youtube.com/watch?v=J68QOBLEItY) [All screencasts on YouTube](https://www.youtube.com/watch?v=4n1SxfK0Uqg&list=PLAgBW0XUpyOVFnpoS6FKDszd8WEvXzg-A)

[Summer heat Any Cables #35 · Jun 2026](https://blog.anycable.io/p/any-cables-35-summer-heat) [CLI‑over‑WebSocket Any Cables #34 · Apr 2026](https://blog.anycable.io/p/any-cables-34-cli-over-websocket) [Durable at Once Any Cables #33 · Feb 2026](https://blog.anycable.io/p/any-cables-33-durable-at-once) [2025 is over Any Cables #32 · Dec 2025](https://blog.anycable.io/p/any-cables-32-2025-is-over)

## Newsletter & Community

-   [Subscribe to our newsletter](https://blog.anycable.io/): releases, tips and case studies.
-   Follow on [X (Twitter)](https://twitter.com/any_cable).
-   Submit issues on [GitHub](https://github.com/anycable/anycable).
-   [Try Slide Quiz](https://github.com/anycable/slide-quiz): live polls for Sli.dev and Reveal.js web presentations powered by AnyCable.
