Roadmap
-------

#### Higher level API for implementing accessories

*Almost Done. See the [New API](https://github.com/KhaosT/HAP-NodeJS#api) in HAP-NodeJS that will be exposed to Homebridge shortly.*

Previously:

> Right now implementing an accessory involves a copying and pasting a large amount of boilerplate code, tweaking it, then grafting it onto a class. There are many roads to a much more developer-friendly API.
>
> - Creating objects then adding callbacks and emitters [proposal](/nfarina/homebridge/issues/57)
> - Subclassing accessory-specific classes (e.g. `class HueLight extends Accessory.Light`).
> - Others?

#### Explore "Bridged Mode"

*Done (in master).*

Previously:

> Right now HomeBridge creates a separate "server" for each accessory, meaning it advertises itself as an independent "object" on your network. The implication is that you now must add each accessory to HomeKit separately, typing in the same PIN code over and over.
>
> HomeKit supports "bridged" accessories where you can add a single bridge that exposes an (arbitrary?) number of "bridged accessories". This way you can add the bridge, enter one PIN code, and get all your accessories into HomeKit in one shot. However, this needs to be tested. And for instance, what happens when the list of accessories changes? Does HomeKit figure this out automatically?
>
> [Some discussion below the merge here](/nfarina/homebridge/pull/54#issuecomment-118391501)

#### Unify Accessories and Platforms?

Accessories were initially designed to be created synchronously from `config.json`, then spun up immediately. This implies that your config file must have all the information needed to create the accessory without any "discovery".

Later, Platforms were added, to provide a means to discover accessories asynchronously at runtime. This is especially useful in situations where adding accessories to `config.json` manually would be prohibitively painful (like adding 80 Hue bulbs).

Upon reviewing the current set of accessories, it feels like most would make more sense as a Platform than as a single accessory.

It might be simpler to just remove Accessories altogether and force developers to implement a Platform for their device, even if it only returns a single accessory.

[Some rationale for this](/nfarina/homebridge/issues/53)

#### Real plugin architecture

The "core" of HomeBridge should just contain the server itself and HAP-NodeJS dependency. It should not have any knowledge of specific devices like LiftMaster, Hue, etc. Those should all be provided by separate plugins, installed on-demand to suit whatever is actually in your home.

We don't need to require separate repos for each accessory, but it might be appropriate to have each accessory published in a separate npm module with a standardized prefix like `homebridge-philips-hue`, `homebridge-liftmaster`, etc.

[More discussion here](/nfarina/homebridge/issues/41)

#### User-friendly Web UI

Right now the only "UI" is manually editing your `config.json` file ([which can be error-prone](/nfarina/homebridge/issues/49#issuecomment-118875337)). It would be nice to be able to simply download HomeBridge and run it, then setup your devices and monitor status via a web UI.

 - Same NodeJS backend, but now exposing a RESTful API
 - Add/remove devices, automatically manage plugins
 - One-click updates for HomeBridge and plugins
 - Notification area for surfacing warning states, upgrade prompts, etc.