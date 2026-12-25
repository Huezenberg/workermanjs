<script>
import {useUserStore} from '../stores/user'
import {useGameStore} from '../stores/game'
import {useMarketStore} from '../stores/market'
import {useMapStore} from '../stores/map'
import {formatFixed} from '../util.js'
import PlantzonesRow from '../components/PlantzonesRow.vue'

export default {
  setup() {
    const userStore = useUserStore()
    const gameStore = useGameStore()
    const marketStore = useMarketStore()
    const mapStore = useMapStore()

    mapStore.$subscribe((mutation, state) => {
      localStorage.setItem('map', JSON.stringify(state))
    })

    userStore.$subscribe((mutation, state) => {
      const start = Date.now()
      localStorage.setItem('user', JSON.stringify(state))
      console.log('userStore subscription took', Date.now()-start, 'ms')
    })

    return { marketStore, userStore, gameStore, mapStore }
  },
  

  components: {
    PlantzonesRow,
  },

  data: () => ({
    wspd: 150,
    mspd: 10,
    luck: 10,
    showGiantValues: false,
    mediahNodes: new Set([1210,1212,1215,1216,1219,1217,1213,1220,1205,1218]),  // these have routing overridden
    towns: [-1],
    filterTown: -1,
    hideTaken: false,
  }),
  methods: {
    formatFixed,

    highlightHash() {
      if (this.$route.hash) {
        const el = document.querySelector(this.$route.hash)
        if (el) {
          el.scrollIntoView()
          el.classList.add("anim")
        }
      }
    },

    setMedianChar(charkey) {
      if (!charkey) return
      const stat = this.gameStore.workerStatic[charkey]
      let pa_wspd = stat.wspd
      let pa_mspdBonus = 0
      let pa_luck = stat.luck
      for (let i = 2; i <= 40; i++) {
        pa_wspd += (stat.wspd_lo + stat.wspd_hi) / 2
        pa_mspdBonus += (stat.mspd_lo + stat.mspd_hi) / 2
        pa_luck += (stat.luck_lo + stat.luck_hi) / 2
      }

      let pa_mspd = stat.mspd * (1 + pa_mspdBonus / 1E6)

      this.wspd = Math.round(pa_wspd / 1E6 * 100) / 100
      this.mspd = Math.round(pa_mspd) / 100
      this.luck = Math.round(pa_luck / 1E4 * 100) / 100
      this.isGiant = this.gameStore.isGiant(charkey)
    },
  },

  computed: {

    allPlantzonesNearestCpTownProfit() {
      const start = Date.now()
      const ret = []
      for (const pzd of Object.values(this.gameStore.plantzones)) {
        const pzk = pzd.key

        // some mediah nodes need deeper search to prevent suggesting Iliya
        const townLimit = this.mediahNodes.has(pzk) ? 3 : 2
        let towns = this.gameStore.dijkstraNearestTowns(pzk, townLimit, undefined, true, false, true)
        towns.sort((a,b) => a[1]-b[1])
        //if (pzk == 1046) console.log(`allPlantzonesNearestCpTownProfit pzk=${pzk} towns:`, towns)
        
        let workData = {}
        let alt_towns_profits = {}
        for (const townPath of Object.values(towns)) {
          const [tnk, cp] = townPath
          const tempData = this.gameStore.profitPzTownArtisans(pzk, tnk, cp)
          //if (pzk == 1046) console.log(`allPlantzonesNearestCpTownProfit pzk=${pzk}`, tnk, tempData)
          if (tnk == 1343) continue // skip Ancado
          if (tempData.connected) {
            alt_towns_profits[tempData.tnk] = tempData.dailyPerCp
            if (!('priceDaily' in workData)) {
              workData = tempData
              continue
            }
            if (tempData.dailyPerCp > workData.dailyPerCp) {
              workData = tempData
            }
          }
        }
        if (!('alt_workers' in workData)) {
          console.log(workData)
          throw new Error(`Failed to calc alt_workers for pzk=${pzk}`)
        }
        const alt_towns = Object.entries(alt_towns_profits).map(([tnk, dailyPerCp]) => ({ tnk, dailyPerCp }))
        alt_towns.sort((a, b) => b.dailyPerCp - a.dailyPerCp) // without lodgage
        workData.alt_towns_profits = alt_towns_profits
        workData.alt_towns = alt_towns
        ret.push(workData)
      }
      console.log('cpt: plantzonesNearestCpTownProfit took', Date.now()-start, 'ms')
      return ret
    },

    allPlantzonesNearestCpTownProfit_sorted() {
      const ret = this.allPlantzonesNearestCpTownProfit.filter(e => {
        if ((this.filterTown != -1) && e.tnk != this.filterTown) return false
        if (this.hideTaken && this.userStore.workedPlantzones.has(e.key.toString())) return false
        return true
      })
      ret.sort((a,b) => {
        if(isFinite(b.dailyPerCp-a.dailyPerCp)) { // desc
          return b.dailyPerCp-a.dailyPerCp; 
        } else {
          return isFinite(a.dailyPerCp) ? -1 : 1;
        }
      })
      return ret
    },
    
    townsFilter() {
      return this.gameStore.townsWithLodging.map(tnk => tnk == 1343 ? -1 : tnk)
    }
  },

  mounted() {
    this.highlightHash()
  },
  updated() {
    this.$nextTick(() => this.highlightHash())
  }
}
</script>

<template>
  <main>
    <div id="toptext">
      <p>
        Os lucros aqui usam os atributos médios de trabalhadores artesãos de nível 40 da cidade (papu, dokebi etc.), com só uma habilidade (+5🔨). O Início tem mais graus, níveis e habilidades.
      </p>
      <p>
        O CP mostrado aqui é separado para cada node. Na prática, vários nodes de recurso podem usar a mesma ligação até a cidade, e o $/CP do conjunto fica maior.
      </p>
      <p>
        Por exemplo, pegar os dois nodes de Figo de Shakatu não custa 3+3, e sim 3+1 CP. Use o Início em vez desta página para contar as ligações reaproveitadas (e também os custos de alojamento e armazém).
      </p>
      <p>
        Não esqueça de escolher o servidor e os preços em Configurações, e veja também a página Recursos. 👺=goblin, 👨=humano, 🐢=gigante. Passe o mouse para saber mais
      </p>
      Só mostrar os que têm como melhor cidade = 
      <select v-model="filterTown">
        <option v-for="tnk in townsFilter" :value="tnk">{{ tnk>=0 ? gameStore.nodeName(tnk) : 'qualquer'}}</option>
      </select>
      esconder ocupados <input type="checkbox" v-model="hideTaken">
    </div>

    <div class="scroll">
      <table class="stickyhead">
        <thead>
          <tr>
            <th rowspan="2">Node</th>
            <th colspan="3">drops por ciclo <span class="fss">[<input type="checkbox" v-model="showGiantValues"> como gigante]</span></th>
            <th colspan="3">melhor cidade</th>
            <th colspan="2">melhor trabalhador</th>
            <th rowspan="2">carga de trabalho</th>
            <th colspan="3">por dia</th>
            <th rowspan="2" v-if="userStore.workedPlantzones.size">
              <abbr class="tooltip nound" title="enviado no Início? (passe o mouse para ver detalhes)
'X% melhor' não considera:
- atributos do trabalhador
- habilidades do trabalhador
- ligações reaproveitadas
- alojamento e armazém">🏠</abbr>
            </th>
          </tr>
          <tr>
            <!--Node-->
            <th class="rowspanned colspanned">sem sorte</th>
            <th class="colspanned">
              com sorte
              <abbr title="os itens sem sorte vêm sempre; estes são EXTRAS, com chance igual ao atributo sorte" class="tooltip">ℹ</abbr>
            </th>
            <th class="colspanned"> valor em $</th>
            <th class="colspanned">nome</th>
            <th class="colspanned">distância</th>
            <th class="colspanned">CP</th>
            <th class="colspanned">tipo</th>
            <th class="colspanned">vel. trab.</th>
            <th class="colspanned">ciclos</th>
            <th class="colspanned">M$</th>
            <th class="colspanned">M$/CP</th>
            <!--taken-->
          </tr>
        </thead>
        <tbody>
          <PlantzonesRow 
            v-for="e in allPlantzonesNearestCpTownProfit_sorted" :id="'drops'+e.key"
            :e="e"
            :showGiantValues="showGiantValues"
          />
        </tbody>
      </table>
    </div>

  </main>
</template>

<style scoped>

.inside {
  font-size: 5px;
  position: absolute;
  bottom: 6px;
  left: 6px;
  z-index: -2;
}

.anim {
  background-color: var(--color-background);
  animation-name: highlight;
  animation-duration: 2s;
}

@keyframes highlight {
  0%   {background-color:var(--color-background); }
  50%  {background-color:hsla(160, 100%, 37%, 0.3); }
  100% {background-color:var(--color-background); }
}
.tooltip {
  cursor: help;
}

</style>
