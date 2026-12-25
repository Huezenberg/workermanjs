<script setup>
import { RouterLink, RouterView } from "vue-router";
import {useGameStore} from './stores/game'
import {useUserStore} from './stores/user'
import {useMarketStore} from './stores/market'
import {useMapStore} from './stores/map'
</script>

<script>
export default {
  async beforeCreate() {
    const userStore = useUserStore()
    const u = localStorage.getItem('user')
    userStore.migrate(u)

    // Desktop app hand-off: ?import=<relative json url> loads an empire exported by
    // bdo-empire (same as Settings > Import), then drops the parameter from the URL.
    const params = new URLSearchParams(window.location.search)
    const importUrl = params.get('import')
    if (importUrl && !/^[a-z]+:|^\/\//i.test(importUrl)) {
      try {
        const json = await (await fetch(importUrl)).json()
        if ('effectivePrices' in json) delete json.effectivePrices
        userStore.$patch(json)
        localStorage.setItem('user', JSON.stringify(userStore.$state))
        console.log('imported empire from', importUrl)
      }
      catch (error) {
        console.warn('empire import failed', importUrl, error)
      }
      params.delete('import')
      const rest = params.toString()
      window.history.replaceState(null, '', window.location.pathname + (rest ? `?${rest}` : '') + window.location.hash)
    }

    const mapStore = useMapStore()
    const p = localStorage.getItem('map')
    mapStore.$patch(JSON.parse(p))

    const gameStore = useGameStore()
    await gameStore.fetchData()  // is needed by Market to access craftables

    const marketStore = useMarketStore()
    const m = localStorage.getItem('market')
    if (m) {
      // always load local first in case api dies
      marketStore.$patch(JSON.parse(m))
    }
    const hour = 3600 * 1000
    if (marketStore.apiDatetime + hour < Date.now()) {
      // todo: handle failure
      marketStore.fetchData()
    }
  }
}
</script>

<template>
  <header>
    <div class="wrapper">
      <nav>
        <RouterLink to="/">Início</RouterLink>
        <RouterLink to="/plantzones">Nodes</RouterLink>
        <RouterLink to="/resources">Recursos</RouterLink>
        <RouterLink to="/settings">Configurações</RouterLink>
        <RouterLink to="/about">Sobre</RouterLink>
      </nav>
    </div>
  </header>

  <RouterView />
</template>

<style scoped>
header {
  line-height: 1.5;
  max-height: 100vh;
}

.logo {
  display: block;
  margin: 0 auto 2rem;
}

nav {
  width: 100%;
  font-size: 12px;
  text-align: center;
  margin-bottom: 1rem;
}

nav a.router-link-exact-active {
  color: var(--color-text);
}

nav a.router-link-exact-active:hover {
  background-color: transparent;
}

nav a {
  display: inline-block;
  padding: 0 1rem;
  border-left: 1px solid var(--color-border);
}

nav a:first-of-type {
  border: 0;
}

@media (min-width: 91024px) {
  header {
    display: flex;
    place-items: center;
    padding-right: calc(var(--section-gap) / 2);
  }

  .logo {
    margin: 0 2rem 0 0;
  }

  header .wrapper {
    display: flex;
    place-items: flex-start;
    flex-wrap: wrap;
  }

  nav {
    text-align: left;
    margin-left: -1rem;
    font-size: 1rem;

    padding: 1rem 0;
    margin-top: 1rem;
  }
}
</style>
