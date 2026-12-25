<script>
import {useUserStore} from '../stores/user'
import {useGameStore} from '../stores/game'
import {formatFixed} from '../util.js'

export default {
  setup() {
    const userStore = useUserStore()
    const gameStore = useGameStore()

    /*userStore.$subscribe((mutation, state) => {
      const start = Date.now()
      localStorage.setItem('user', JSON.stringify(state))
      console.log('userStore subscription took', Date.now()-start, 'ms')
    })*/

    return { gameStore, userStore }
  },

  props: {
    show: {
      type: Boolean,
      default: false
    }
  },

  created() {
    this.fetchData()
  },

  data: () => ({
    houses: {},
    towns: [-1],
    usages: [-1],
    levels: [-1],
    filterTown: -1,
    filterUsage: -1,
    filterLevel: -1,
    selectedHouse: -1,
  }),

  computed: {
    filteredTowns() {
      const s = new Set([-1])
      for (const [k, v] of Object.entries(this.houses))
        if (this.filterUsage == -1 || this.filterUsage in v.CraftList)
          if (this.filterLevel == -1 || this.filterLevel <= v.CraftList[this.filterUsage])
            if (v.affTown != 694)  
              s.add(v.affTown)
      return [...s].sort((a,b)=>a-b)
    },

    filteredUsages() {
      const s = new Set([-1])
      for (const [k, v] of Object.entries(this.houses))
        if (this.filterTown == -1 || v.affTown == this.filterTown)
          for (const [u, l] of Object.entries(v.CraftList))
            if (u > 10)
              s.add(u)
      return [...s].sort((a,b)=>a-b)
    },

    filteredLevels() {
      const s = new Set([-1])
      if (this.filterUsage != -1) {
        for (const [k, v] of Object.entries(this.houses))
          if (this.filterTown == -1 || v.affTown == this.filterTown)
            if (this.filterUsage in v.CraftList)
              s.add(v.CraftList[this.filterUsage])
      }
      return [...s].sort((a,b)=>a-b)
    },

    filteredHouses() {
      const ret = []
      for (const [k, v] of Object.entries(this.houses)) {
        if (this.filterTown == -1 || v.affTown == this.filterTown)
          if (this.filterUsage == -1 || this.filterUsage in v.CraftList)
            if (this.filterLevel == -1 || this.filterLevel <= v.CraftList[this.filterUsage])
              ret.push(Number(k))
      }
      //console.log('filteredHouses', ret)
      return ret
    },
  },

  methods: {
    formatFixed,

    async fetchData() {
      this.houses = await (await fetch(`data/houseinfo.json`)).json()
      const _towns = new Set([-1])
      const _usages = new Set([-1])
      for (const [hk, info] of Object.entries(this.houses)) {
        _towns.add(info.affTown)

        for (const [u, lvl] of Object.entries(info.CraftList)) {
          if (u > 10)
            _usages.add(u)
        }

        this.houses[hk].CPfull = this.houses[hk].CP
        let dep = info.needHouseKey
        while (dep) {
          this.houses[hk].CPfull += this.houses[dep].CP
          dep = this.houses[dep].needHouseKey
        }
      }
      this.towns = _towns
      this.usages = [..._usages].sort((a,b)=>a-b)
    },

    addWorkshop(hk) {
      this.userStore.userWorkshops[hk] = { ...this.userStore.defaultUserWorkshop }
    },

    deleteWorkshop(hk) {
      delete this.userStore.userWorkshops[hk]
    },

    deleteAll() {
      this.userStore.userWorkshops = {}
    },
  },

  
  
}
</script>

<template>
  <h3>🏭Configurar oficinas</h3>

  <table class="sa">
    <tr>
      <th>Casa</th>
      <th>
        nome
        <abbr class="tooltip" title="só para exibição">ℹ</abbr>
      </th>
      <th>
        tipo de trabalho
        <abbr class="tooltip" title="usado para contar algumas habilidades do trabalhador.
também, só a produção em massa aceita vários trabalhadores ao mesmo tempo.">ℹ</abbr>
      </th>
      <th>
        carga de trabalho
      </th>
      <th>
        $/ciclo 
        <abbr title="use a calculadora de lucro de oficinas de Sho e a de comércio e caixas de gpw para descobrir.
Para caixas, informe o lucro de 1 caixa. Se um trabalhador com habilidade de embalagem +1/+3 ocupar esta oficina, isso entra na conta." class="tooltip">ℹ</abbr>
      </th>
      <th>
        CP
        <abbr title="Custo total para usar a oficina, com:
1) a própria oficina;
2) as casas em sequência até a oficina (*depois* das casas escolhidas automaticamente, mostradas em Início > configurar cidade > Custo encontrado);
3) o armazém para os materiais que entram e saem, se (2) não bastar.
Só não inclua aqui o alojamento do trabalhador que vai ocupar a oficina. Mas, se a sequência de casas tiver alojamento, reduza (2) de acordo.
A sequência de casas pode dar armazém e alojamento também para outras oficinas da cidade. Nesse caso, use o CP médio (some os custos em CP de todas as oficinas e divida pelo número de oficinas ativas)." class="tooltip">ℹ</abbr>
      </th>
      <th>ação</th>
    </tr>

    <tr v-for="v, hk in userStore.userWorkshops">
      <td>
        {{ gameStore.uloc.char[hk] }}
      </td>
      <td><input class="w5em" v-model.number="v.label"/></td>
      <td><select v-model="v.industry">
        <option value="unk">desconhecido</option>
        <option value="jewelry">joalheria</option>
        <option value="mass">em massa</option>
        <option value="weap">arma</option>
        <option value="tool">ferramenta</option>
        <option value="furn">móveis</option>
        <option value="costume">traje</option>
        <option value="refine">refino</option>
        <option value="siege">cerco</option>
        <option value="mount">montaria</option>
        <option value="exclus">exclusivo</option>
        <option value="pack">embalar</option>
        <option value="make">fabricar</option>
        <option value="pack_produce">embalar_agrícolas</option>
        <option value="pack_herb">embalar_ervas</option>
        <option value="pack_mushr">embalar_cogumelos</option>
        <option value="pack_fish">embalar_peixe</option>
        <option value="pack_timber">embalar_madeira</option>
        <option value="pack_ore">embalar_minério</option>
      </select></td>
      <td><input type="number" class="w5em" v-model.number="v.manualWorkload"/></td>
      <td><input type="number" class="w7em" v-model.number="v.manualCycleIncome"/></td>
      <td><input type="number" class="w5em" v-model.number="v.manualCp"/></td>
      <td><button @click="deleteWorkshop(hk)">apagar</button></td>
    </tr>

  </table>
  
  <div style="float: right;">
    <button @click="deleteAll()" title="menos as ocupadas">apagar todas</button>
  </div>

  nova oficina:<br/>
  
  <table class="borderless">
    <tr>
      <td>cidade</td>
      <td>
        <select v-model="filterTown">
          <option v-for="tk in filteredTowns" :value="tk">{{ tk>=0 ? gameStore.uloc.town[tk] : 'qualquer'}}</option>
        </select>
      </td>
    </tr>
    <tr>
      <td>uso</td>
      <td>
        <select v-model="filterUsage">
          <option v-for="u in filteredUsages" :value="u">{{ u>=0 ? gameStore.uloc.housetype[u] + ' ' + u : 'qualquer'}}</option>
        </select>
      </td>
    </tr>
    <tr>
      <td>nível</td>
      <td>
        <select v-model="filterLevel">
          <option v-for="l in filteredLevels" :value="l">{{ l>=0 ? l + '+' : 'qualquer'}}</option>
        </select>
      </td>
    </tr>
    <tr>
      <td>casa</td>
      <td>
        <select v-model="selectedHouse">
          <option v-for="hk in filteredHouses" :value="hk">{{ hk }} {{ gameStore.uloc.char[hk] }} {{ hk in userStore.userWorkshops ? '✔️' : '' }}</option>
        </select>
        <span v-if="selectedHouse in userStore.userWorkshops" class="fsxs">
          já está na lista!
        </span>
      </td>
    </tr>
  </table>

  <button :disabled="selectedHouse == -1 || selectedHouse in userStore.userWorkshops" @click="addWorkshop(selectedHouse)">
    adicionar às minhas oficinas
  </button>
  
  {{  }}
  <abbr class="tooltip" title="Marcar uma casa como oficina não impede que ela seja usada como alojamento ou armazém automático no Início. Você precisa cuidar disso manualmente.">ℹ</abbr>

</template>

<style scoped>

.tooltip {
  cursor: help;
}

</style>