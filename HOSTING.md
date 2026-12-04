# StreamHub One Main Profile

This guide and `main-profile-config.json` apply exclusively to StreamHub One
v93, distributed from
`Desi/plugins/StreamHubOne.cs3` in `rehan3245/rexa-plus-server`. They do not
configure any other plugin or feed entry. The compiled package is not modified.

## Main Profile configuration

The sidecar defines nine Main Profile hubs: Netflix, HBO, Disney+, Paramount+,
Indian Movies, South Indian Movies, Series, K-Drama, and Chinese Drama. Each
hub has a Recently Added category, and every built-in or custom category
supports a Recently Added view. Category filters use normalized platform,
genre, label, language, and type IDs from StreamHub One's enabled-provider
registry. The screenshot's 48 providers are treated as a dynamic registry;
the count is informational and is not hard-coded as an enablement limit.

Custom categories and subcategories can be created, enabled or disabled, and
reordered. Their preferences are device-local. Hub-title activation toggles
subcategories below the title. Touch layouts use tap and swipe; TV navigation
uses D-pad focus, directional row movement, focus visibility, and Back-to-
collapse behavior. Poster preferences are user-adjustable and default to the
values visible in the screenshots: TMDB, bttr.cc, ratings-bar overlay, IMDb /
Rotten Tomatoes / Metacritic, quality tags on, English, and TMDB w780.

The Kids profile is not implemented and no Kids content or categories are
included. Only a disabled `futureProfiles.kids` extension point is reserved for
a later phase.

## Distribution and runtime boundary

The existing StreamHub One v93 entry in `Desi/plugins.json` distributes the
compiled plugin. `main-profile-config.json` is a separate configuration
sidecar; the current CloudStream feed format has no field that loads it or
configures a Main Profile home screen. Hosting the sidecar alone does not
change the app UI or provider settings.

A runtime consumer for StreamHub One would need these modules:

```ts
interface ProviderAdapter {
  listEnabledProviders(): Promise<ProviderRef[]>;
  loadItems(query: ContentQuery): Promise<ProviderItem[]>;
}

interface MainProfileStore {
  load(): Promise<MainProfileConfig>;
  save(config: MainProfileConfig): Promise<void>;
}

interface HomeNavigationHost {
  registerHomeEntry(id: "streamhub-one", view: MainProfileHome): void;
  setPluginSwitcherVisible(visible: boolean): void;
}
```

`ProviderAdapter` normalizes results from StreamHub One's enabled providers.
`MainProfileStore` merges new defaults by stable ID while preserving local
category choices. The responsive home view queries the selected hub/category
and renders touch-friendly rows or D-pad-focusable TV rows.

Registering StreamHub One as the app's primary home entry and hiding the
plugin-switcher popup are host-navigation operations. They cannot be applied
through this plugin feed or sidecar; no host navigation implementation is
present here. No other plugin configuration is changed by this sidecar.
