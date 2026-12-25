<script>
import {useGameStore} from '../stores/game'
import {useUserStore} from '../stores/user'
import {useMarketStore} from '../stores/market'
import {formatFixed} from '../util.js'
import ItemIcon from '../components/lo/ItemIcon.vue'
import ModalDialog from '../components/ModalDialog.vue'
import WorkerEdit from '../components/WorkerEdit.vue'
import WorkshopsConfig from '../components/WorkshopsConfig.vue'
import TradingConfig from '../components/TradingConfig.vue'
import PriceInput from '../components/lo/PriceInputAbbrHeld.vue'

export default {
  setup() {
    const gameStore = useGameStore()
    const userStore = useUserStore()
    const marketStore = useMarketStore()

    userStore.$subscribe((mutation, state) => {
      const start = Date.now()
      localStorage.setItem('user', JSON.stringify(state))
      console.log('userStore subscription took', Date.now()-start, 'ms')
    })

    return { gameStore, userStore, marketStore }
  },
  components: {
    ItemIcon,
    ModalDialog,
    WorkerEdit,
    WorkshopsConfig,
    TradingConfig,
    PriceInput,
  },
  data: () => ({
    workerDialogVisible: false,
    workshopsConfigVisible: false,
    tradingConfigVisible: false,
    highlightPending: false,
    importDialogVisible: false,
  }),
  watch: {
    'userStore.selectedRegion': {
      handler(newValue, oldValue) {
        this.marketStore.fetchData()
      }
    },
  },
  methods: {
    formatFixed,

    reload() {
      this.marketStore.ready = false
      this.marketStore.fetchData()
    },

    highlightHash() {
      if (!this.highlightPending)
        return

      console.log('highlighting', this.$route.hash, this.highlightPending)

      if (this.$route.hash) {
        const el = document.querySelector(this.$route.hash)
        if (el) {
          this.highlightPending = false
          el.scrollIntoView()
          el.classList.add("anim")
        }
      }
    },

    fileParse(event) {
      let str = event.target.result
      let json = JSON.parse(str)
      if ('effectivePrices' in json) delete json.effectivePrices;
      this.userStore.$patch(json)
      this.importDialogVisible = false
    },

    fileImport(event) {
      if (!event) return
      const fileList = event.target[0].files
      if (fileList.length < 1) return
      const file = fileList[0]
      console.log('fileImport', file)
      let reader = new FileReader()
      reader.onload = this.fileParse
      reader.readAsText(file)
    },

    fileExport() {
      var a = document.createElement("a")
      let out = { 
        customPrices: this.userStore.customPrices,
        keepItems: this.userStore.keepItems,
        effectivePrices: this.marketStore.prices,
        farmingWorkerSilverPerDay: this.userStore.farmingProfitPerWorker * 1E6,
      }
      const str = JSON.stringify(out)
      var file = new Blob([str], {type: 'text/plain'});
      a.href = URL.createObjectURL(file);
      a.download = 'custom_prices.json';
      a.click();
    },

    clearCustomPrices() {
      this.userStore.customPrices = {}
      this.userStore.keepItems = {}
    },
  },
  
  mounted() {
    this.highlightPending = true
    this.highlightHash()
  },

  updated() {
    this.$nextTick(() => {
      this.highlightHash()
    })
  }
}
</script>

<template>
  <ModalDialog v-model:show="importDialogVisible">
    <form @submit.prevent="fileImport($event)">
      <input type="file" accept=".json" @click="fileImport()" />
      <button>importar</button>
    </form>
  </ModalDialog>
  <ModalDialog v-model:show="workerDialogVisible">
    <WorkerEdit 
      :workerEditing="userStore.defaultWorker" 
      :initialProfit="0" 
      v-model:show="workerDialogVisible"
    />
  </ModalDialog>
  <ModalDialog v-model:show="workshopsConfigVisible">
    <WorkshopsConfig/>
  </ModalDialog>
  <ModalDialog v-model:show="tradingConfigVisible">
    <TradingConfig/>
  </ModalDialog>
  <main>
    <div id="toptext">
      <div class="settings-tiles">

        <div class="settings-tile">
          
          <div>
            Servidor: <select v-model="userStore.selectedRegion" @change="fetchMarket">
              <option>NA</option>
              <option>EU</option>
              <option>RU</option>
              <option>KR</option>
              <option>JP</option>
              <option>TW</option>
              <option>SA</option>
              <option>ASIA</option>
              <option>MENA</option>
              <option>CEU</option>
              <option>CNA</option>
            </select>
            
            <br/>
            ⤷ armazém inicial: {{ userStore.baseStorage }}
            (<input type="checkbox" id="vp_t" v-model="userStore.storageVP">
            <label for="vp_t">Pacote Econômico sempre ativo</label>) 
          </div>

          <div>
            Imposto: <select v-model="userStore.selectedTax">
              <option value="0.65">0.65 (0)</option>
              <option value="0.65325">0.65325 (1000)</option>
              <option value="0.6565">0.6565 (4000)</option>
              <option value="0.65975">0.65975 (7000)</option>
              <option value="0.65975">0.69225 (7000 + anel)</option>
              <option value="0.845">0.845 (0 + Pacote)</option>
              <option value="0.84825">0.84825 (1000 + Pacote)</option>
              <option value="0.8515">0.8515 (4000 + Pacote)</option>
              <option value="0.85475">0.85475 (7000 + Pacote)</option>
              <option value="0.88725">0.88725 (7000 + anel + Pacote)</option>
              <option value="1">1 (só guardar)</option>
            </select>
          </div>
        </div>


        <div class="settings-tile">
          <div>Trabalhador padrão ao contratar:</div>
          <div>
            <input type="radio" name="dw" id="dw_f" :value="false" v-model="userStore.useDefaultWorker" />
            <label for="dw_f">Goblin Artesão aleatório</label>
          </div>
          <div>
            <input type="radio" name="dw" id="dw_t" :value="true" v-model="userStore.useDefaultWorker" />
            <label for="dw_t">Personalizado ({{ formatFixed(gameStore.workerStatsOnPlantzone(userStore.defaultWorker).wspd, 2) }}🔨
              {{ formatFixed(gameStore.workerStatsOnPlantzone(userStore.defaultWorker).mspd, 2) }}🦶
              {{ formatFixed(gameStore.workerStatsOnPlantzone(userStore.defaultWorker).luck, 2) }}🍀)
              <button @click="workerDialogVisible = true">editar</button>
            </label>
          </div>
        </div>


        <div class="settings-tile">
          
          🌻Cultivo 
          <input type="checkbox" id="fe_t" v-model="userStore.farmingEnable">
          <label for="fe_t" style="margin-right: 0.4em;">ativar</label>
          <span v-if="userStore.farmingEnable">
            <div class="slider-container">
              <span>F2P</span>
              <input 
                type="range"
                style="width:4em"
                v-model.number="userStore.farmingP2WShare" 
                min="0"
                max="80"
                step="10"
              >
              <span>P2W</span>
            </div> 
            (usando {{ 80 - userStore.farmingP2WShare }}CP)
            <div style="display: flex;">
              <div>
                Lucro total de 10 cercas grandes (use o <a href="https://bit.ly/MagicalFarmingProfit">MFP</a> para estimar):<br/>
                  <input type="number" class="float4" v-model.number="userStore.farmingProfit">
                  M$/dia com 10 trabalhadores 
                <br/>
                  <input type="number" class="float4" v-model.number="userStore.farmingBareProfit">
                  M$/dia sem trabalhadores (metade da velocidade de crescimento)
              </div>
            </div>
          </span>
        </div>

        <div class="settings-tile">
          🏭Oficinas
          <div>
            <button @click="workshopsConfigVisible = true">configurar</button>
            <button @click="tradingConfigVisible = true">calculadora de comércio</button>
          </div>
        </div>

        <div v-if="0" class="settings-tile">
          🏛️Palácio
          <input type="checkbox" id="pe_t" v-model="userStore.palaceEnable">
          <label for="pe_t">ativar (usa 5 CP)</label>
          <div v-if="userStore.palaceEnable">
            Lucro de um trabalhador: 
            <input type="number" class="float4" v-model.number="userStore.palaceProfit">
            M$/dia
          </div>
        </div>


        <div class="settings-tile">
          🗺️ Mapa
          <div>
            <input type="checkbox" id="vi_hie" v-model="userStore.mapHideInactive"> esconder inativos
          </div>
          <div>
            <input type="number"
              class="w3em"
              min="20"
              max="50"
              v-model="userStore.mapIconSize"> px nos ícones
          </div>
        </div>

      </div>



      <div class="spacer"></div>
      Preços do mercado:
      <abbr v-if="marketStore.apiFetching" class="tooltip nound" :title="'buscando'">⏳</abbr>
      <abbr v-else-if="marketStore.apiAlive" class="tooltip nound" :title="'todos os preços encontrados'">✓</abbr>
      <abbr v-else-if="marketStore.apiPartial" class="tooltip nound" :title="`sem preço nos dois sites: ${marketStore.apiMissingCount}`">⚠️</abbr>
      <abbr v-else class="tooltip nound" :title="'nenhum preço encontrado'">❌</abbr>
      &nbsp;<button @click="reload()">atualizar</button>
      <p>Por padrão, tudo que o mercado aceita é vendido no Mercado Central (com imposto).</p>
      <p>Se o item é para seu uso, marque Guardar (= sem imposto) e/ou digite um preço personalizado: 
        <button @click="importDialogVisible = true">importar</button>
        <button @click="fileExport()">exportar</button>
        <button @click="clearCustomPrices()">limpar</button>
      </p>

    </div>
    <div class="scrollable">
      <table class="stickyhead">
        <thead>
          <tr>
            <th>Item</th>
            <th>Mercado</th>
            <th>Personalizado</th>
            <th>Guardar</th>
            <th>Efetivo</th>
          </tr>
        </thead>
        <tbody>
          <tr v-for="ik in gameStore.itemKeys" :id="'item'+ik">
            <td>
              <a :href="this.userStore.externalItemUrl+ik">
                <ItemIcon :ik="ik" :with_name="true"/>
              </a>
              {{ ' ' }}
              <span v-if="ik in marketStore.calculatedPrices">
                <abbr class="tooltip" :title="'contém:\n'+Object.entries(marketStore.calculatedPrices[ik]).map(([cik, cqty]) => formatFixed(cqty, 3) + ' ' + gameStore.uloc.item[cik]).join('\n')">ℹ</abbr>
              </span>
            </td>
            <td class="tar">
              <a v-if="ik in marketStore.apiPrices" :href="this.marketStore.itemPriceUrl(ik)">
                {{ formatFixed(marketStore.apiPrices[ik]) }}
              </a>
              <template v-else>
                {{ formatFixed(gameStore.vendorPrices[ik]) }}
              </template>
            </td>
            <td>
              <PriceInput v-model="userStore.customPrices[ik]" :defaultValue="marketStore.apiPrices[ik] || marketStore.prices[ik]"/>
            </td>
            <td class="tac">
              <input type="checkbox" :disabled="ik in gameStore.vendorPrices" v-model="userStore.keepItems[ik]">
            </td>
            <td class="tar">
              {{ formatFixed(marketStore.prices[ik]) }}
            </td>
          </tr>
        </tbody>
      </table>

    </div>
  </main>
</template>

<style scoped>

.spacer {
  height: 0.5em;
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
.nound {
  text-decoration: none;
}
input[type="radio"] + label {
  margin-left: 0.3em;
  margin-right: 0.5em;
}

input[type="checkbox"] + label {
  margin-left: 0.3em;
}

.settings-tiles {
  display: flex;
  flex-wrap: wrap;
}

.settings-tile {
  width: auto;
  padding: 4px;
  margin: 2px;
  border: 1px solid gray;
  border-radius: 2px;
}

.stickyhead tr {
  scroll-margin-top: 30px;  /* for navigating to the row */
}

</style>
