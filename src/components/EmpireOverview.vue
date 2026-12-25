<script>
import {useUserStore} from '../stores/user'
import {useRoutingStore} from '../stores/routing'
import {useGameStore} from '../stores/game'
import {useMarketStore} from '../stores/market'
import {formatFixed, strShortenLeft} from '../util.js'
import WorkerJobDescription from '../components/WorkerJobDescription.vue'
import ItemIcon from '../components/lo/ItemIcon.vue'

export default {
  setup() {
    const userStore = useUserStore()
    const routingStore = useRoutingStore()
    const gameStore = useGameStore()
    const marketStore = useMarketStore()

    /*userStore.$subscribe((mutation, state) => {
      const start = Date.now()
      localStorage.setItem('user', JSON.stringify(state))
      console.log('userStore subscription took', Date.now()-start, 'ms')
    })*/

    return { gameStore, userStore, routingStore, marketStore }
  },

  emits: [
    'panToPaPos',
  ],

  components: {
    WorkerJobDescription,
    ItemIcon,
  },

  data: () => ({
    activeTab: 'daily',
    selectedRedirect: -1,
    selectedSearchRange: 12,
  }),

  methods: {
    formatFixed,
    strShortenLeft,
  },

  computed: {
    untakenPlantzonesNearestCpTownProfit() {
      const start = Date.now()
      const userStore = useUserStore()
      const gameStore = useGameStore()
      
      let worldList = []
      this.gameStore.townsWithLodging.forEach(tnk => {
        if (tnk == 1343 && !userStore.activateAncado) return
        // more than needed, discard after sorting
        const townList = this.gameStore.dijDiscountedNearestPlantzones(tnk, this.selectedSearchRange)
        //if (tnk == 1) console.log(tnk, townList)
        worldList[tnk] = townList
      })

      //console.log('worldList', worldList)
      let ret = []
      for (const [tnk, townInput] of Object.entries(worldList)) {
        //const townOutput = []
        townInput.forEach(([pzk, mapCp, path]) => {
          //if (tnk == 1) console.log(tnk, pzk)
          //if (pzk == 136) console.log('best 136')
          if (this.userStore.workedPlantzones.has(pzk.toString())) return
          const candidate = gameStore.profitPzTownArtisans(pzk, tnk, mapCp)
          if (!candidate.connected) {
            return
          }
          candidate.path = path
          const tk = gameStore.tnk2tk(tnk)

          const storageTk = this.selectedRedirect < 0 ? tk : gameStore.tnk2tk(this.selectedRedirect)  // 0 -> undefined -> search for best
          const itemKeys = this.selectedRedirect == -2 ? new Set() : gameStore.plantzones[pzk].itemkeys
          const addInfraInfo = userStore.townInfraAddCost(tk, 1, itemKeys, storageTk)
          candidate.townCp = addInfraInfo.cost
          candidate.townCpTooltip = addInfraInfo.tooltip
          candidate.dailyPerCp = candidate.priceDaily / (candidate.cp + candidate.townCp)
          //if (tnk == 1 && pzk == 136) console.log('best 136', addInfraInfo, candidate.dailyPerCp)
          if (isNaN(candidate.dailyPerCp)) return
          //candidate.deltaEff = userStore.jobEfficiencyDelta(candidate.priceDaily, candidate.cp + candidate.townCp)
          //if (isNaN(candidate.deltaEff)) return
          ret.push(candidate)
          //townOutput.push(candidate)
        })
        /*for (const candidate of townOutput) {
          if (tnk == 1) console.log('cpt: untakenPlantzonesNearestCpTownProfit:', candidate.name, candidate.cp)
          ret.push(candidate)
        }*/
      }
      ret.sort((a,b) => b.dailyPerCp-a.dailyPerCp)
      console.log('cpt: untakenPlantzonesNearestCpTownProfit took', Date.now()-start, 'ms')
      return ret
    },
  },
}
</script>

<template>
  <nav style="margin-top: 0.5rem; margin-bottom: 0.5rem;">
    <span @click="activeTab = 'daily'" :class="{tab: 1, green: activeTab != 'daily'}">Produção por dia</span>
    <span @click="activeTab = 'worst'" :class="{tab: 1, green: activeTab != 'worst'}">Piores em uso</span>
    <span @click="activeTab = 'best'" :class="{tab: 1, green: activeTab != 'best'}">Melhores livres</span>
  </nav>

  <div v-if="activeTab == 'daily'">
    <table class="stickyhead">
      <thead>
        <tr>
          <th>Item</th>
          <th>Qtd.</th>
          <th>M$</th>
        </tr>
      </thead>
      <tbody>
        <tr v-for="count, ik in userStore.jobsTally">
          <td>
            <ItemIcon :ik="Number(ik)" :with_name="true"/>
          </td>
          <td class="right">
            {{ formatFixed(count, count < 1 ? 2 : (count < 10 ? 1 : 0)) }}
          </td>
          <td class="right">
            {{ formatFixed(this.marketStore.priceBunch({[ik]: count}).val / 1E6, 2) }}
          </td> 
        </tr>
      </tbody>
    </table>

    Total de ciclos:<br/>
    🗺️nodes: {{ formatFixed(userStore.cyclesTally.pz) }}<br/>
    <template v-if="userStore.cyclesTally.workshop > 0">
      🏭oficinas: {{ formatFixed(userStore.cyclesTally.workshop) }}<br/>
    </template>
    🌻cultivo: <abbr class="tooltip" title="não dá para saber, depende do clima">0</abbr><br/>
    = {{ formatFixed(userStore.cyclesTally.chicken) }} frangos/dia
  </div>


  <template v-if="activeTab == 'worst'">
    <span class="fsxs">
      Em ordem de eficiência, com o trabalhador que você enviou. O node pode ser bom e estar com um trabalhador ruim!
    </span>
    <table class="stickyhead">
      <thead>
        <tr>
          <th rowspan="2">cidade</th>
          <th rowspan="2">trabalho</th>
          <th rowspan="2">M$/dia</th>
          <th colspan="2">CP</th>
          <th rowspan="2">
            eficiência
            <abbr class="tooltip" title="lucro dividido pelo CP">ℹ</abbr>
          </th>
        </tr>
        <tr>
          <th class="rowspanned colspanned">
            &nbsp;trabalho <abbr class="tooltip" title="custo do node OU custo da casa (nas oficinas)">ℹ</abbr>
          </th>
          <th class="colspanned">
            cidade <abbr class="tooltip" title="alojamento do trabalhador + armazém dos materiais">ℹ</abbr>
          </th>
        </tr>
      </thead>
      <tbody>
        <tr v-for="{w, i, ipc} in userStore.workersSortedByIncomePerCp">
          <td>
            <span @click="$emit('panToPaPos', this.gameStore.nodes[w.tnk].pos, -7)" class="clickable">
              {{ gameStore.uloc.town[gameStore.tnk2tk(w.tnk)] }}
            </span>
          </td>
          <td class="">
            <div class="hlim parent">
              <template v-if="this.gameStore.jobIsPz(w.job)">
                <span class="hlim left clickable" @click="$emit('panToPaPos', this.gameStore.nodes[w.job.pzk].pos)">
                  {{ gameStore.parentNodeName(w.job.pzk) }}
                </span>
                <span class="hlim right">
                  <template v-for="k in gameStore.plantzones[w.job.pzk].itemkeys">
                    <RouterLink tag="a" :to="{path: './settings', hash: '#item' + k}">
                      <ItemIcon :ik="Number(k)"/>
                    </RouterLink>
                  </template>
                </span>
              </template>
              <span v-else class="hlim left">
                <WorkerJobDescription :w="w"/>
              </span>
            </div>
          </td>
          <td class="tac">{{ formatFixed(i, 2) }}</td>
          <td class="tac">{{ formatFixed(userStore.workerSharedConnectionCP(w), 2) }}</td>
          <td class="tac">{{ formatFixed(userStore.workerSharedLodgageCP(w).value, 2) }}</td>
          <td class="tac">{{ formatFixed(ipc, 2) }}</td>
        </tr>
      </tbody>
    </table>
  </template>

  <template v-if="activeTab == 'best'">
    <span class="fsxs">
      Compara
      <select v-model="selectedSearchRange" class="fsxs">
        <option>12</option>
        <option>24</option>
        <option>36</option>
        <option>48</option>
      </select>
      nodes livres mais próximos (em CP) de cada cidade. Usa os atributos medianos de artesãos de nível 40. Guardar em:
      <select v-model="selectedRedirect" class="fsxs">
        <option value="-2">ignorar o custo do armazém</option>
        <option value="-1">cidade do trabalhador</option>
        <option value="0">armazém mais barato 🧊</option>
        <option v-for="tnk in gameStore.townsWithRedirectableStorage" :value="tnk">
          {{ gameStore.uloc.node[tnk] }}
        </option>
      </select>
    </span>

    <table class="stickyhead">
      <thead>
        <tr>
          <th>🛏️cidade</th>
          <th>trabalho</th>
          <th>trabalhador</th>
          <th>+M$/dia</th>
          <th>+CP</th>
          <th>M$/dia/CP</th>
          <th v-if="0">+eficiência</th>
        </tr>
      </thead>
      <tbody>
        <tr v-for="j in untakenPlantzonesNearestCpTownProfit">
          <td>
            <span @click="$emit('panToPaPos', this.gameStore.nodes[j.tnk].pos)" class="clickable">
              {{ gameStore.nodeName(j.tnk) }}
            </span>
            
          </td>
          <td>
            <div class="hlim parent">
              <span @click="$emit('panToPaPos', this.gameStore.nodes[j.key].pos)" class="hlim left clickable">
                {{ gameStore.parentNodeName(j.key) }}
              </span>
              <span class="hlim right">
                <template v-for="k in j.itemkeys">
                  <RouterLink tag="a" :to="{path: './settings', hash: '#item' + k}">
                    <ItemIcon :ik="Number(k)"/>
                  </RouterLink>
                </template>
              </span>
            </div>
            
          </td>
          <td class="tac">
            <abbr v-if="j.alt_workers" class="tooltip nound" :title="j.alt_workers.map(obj => `${gameStore.uloc.char[obj.charkey]}: ${formatFixed(obj.priceDaily, 2)} M$/dia = ${formatFixed(100*obj.priceDaily/j.priceDaily)}%`).join('\n')">{{ {'goblin':'👺','giant':'🐢', 'human':'👨'}[j.kind] }}</abbr>
          </td>
          <td class="tac">
            {{ formatFixed(j.priceDaily, 2) }}
          </td>
          <td class="tac">
            <abbr :title="Array.from(j.path, nk => `${routingStore.routing.autotakenNodes.has(nk) ? 0 : gameStore.nodes[nk].CP} ${gameStore.uloc.node[nk]}`).join('\n')" class="tooltip">
              {{ formatFixed(j.cp) }}
            </abbr>+<abbr :title="j.townCpTooltip" class="tooltip">{{ formatFixed(j.townCp) }}</abbr>={{ formatFixed(j.cp + j.townCp) }}
          </td>
          <td class="tac">
            {{ formatFixed(j.dailyPerCp, 2) }}
          </td>
          <td v-if="0" class="tac">
            {{ formatFixed(j.deltaEff, 3, true) }}
          </td>
        </tr>
      </tbody>
    </table>
  </template>

</template>

<style scoped>
div.limited {
  max-height: 50vh;
}

header {
  line-height: 1.5;
  max-height: 100vh;
}

nav {
  width: 100%;
  font-size: 12px;
  text-align: center;
  margin-bottom: 1rem;
}
nav span {
  display: inline-block;
  padding: 0 1rem;
  border-left: 1px solid var(--color-border);
  cursor: pointer;
}

nav span:first-of-type {
  border: 0;
}

nav span.green:hover {
  background-color: hsla(160, 100%, 37%, 0.2);
}

.reducible {
  overflow: hidden;
  text-overflow: ellipsis;
  white-space: nowrap;
  max-width: 11em;
}

.hlim.parent {
  display: flex;
  max-width: 20em;
}

.hlim.left {
  overflow: hidden;
  text-overflow: ellipsis;
  white-space: nowrap;
  flex: 0 1 auto;
}

.hlim.right {
  flex: 0 0 auto;
}

.tooltip {
  cursor: help;
}

.nound {
  text-decoration: none;
}

</style>