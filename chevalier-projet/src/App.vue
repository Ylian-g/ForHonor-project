<template>
  <div id="app">
    <div class="game-container">
      <h1 class="game-title">For Honor</h1>

      <div class="main-content">
        <div class="left-section">
          <PlayerPanel
            name="Chevalier"
            role="Joueur"
            :hp="playerHp"
            :max-hp="playerMaxHp"
          />
          <PlayerPanel
            :name="enemyName"
            role="Boss"
            :hp="enemyHp"
            :max-hp="enemyMaxHp"
          />
        </div>

        <div class="right-section">
          <ActionButtons
            :is-disabled="isGameOver"
            @attack-light="attackLight"
            @attack-heavy="attackHeavy"
            @heal="heal"
          />
          <StatusMessage :message="statusMessage" />
          <div class="game-controls">
            <div class="difficulty-section">
              <span class="difficulty-label">Difficulté :</span>
              <button
                :class="{ active: difficulty === 'facile' }"
                @click="setDifficulty('facile')"
                :disabled="!isGameOver"
              >
                Facile
              </button>
              <button
                :class="{ active: difficulty === 'normal' }"
                @click="setDifficulty('normal')"
                :disabled="!isGameOver"
              >
                Normal
              </button>
              <button
                :class="{ active: difficulty === 'difficile' }"
                @click="setDifficulty('difficile')"
                :disabled="!isGameOver"
              >
                Difficile
              </button>
            </div>

            <button class="reset-button" @click="resetGame">
              Rejouer une partie
            </button>
          </div>
        </div>
      </div>
    </div>
  </div>
</template>

<script>
import PlayerPanel from './components/PlayerPanel.vue'
import ActionButtons from './components/Actionbuttons.vue'
import StatusMessage from './components/Statusmessage.vue'

export default {
  name: 'App',
  components: {
    PlayerPanel,
    ActionButtons,
    StatusMessage
  },
  data() {
    return {
      playerHp: 100,
      playerMaxHp: 100,
      enemyHp: 100,
      enemyMaxHp: 100,
      statusMessage: 'Le Duel commence ! Bonne chance !',
      isGameOver: false,
      difficulty: 'facile',
      wins: 0,
      losses: 0,
      enemyNames: {
        facile: 'Gueux des plaines',
        normal: 'Chevalier vétéran',
        difficile: 'Garde royale'
      }
    }
  },
  computed: {
    enemyName() {
      return this.enemyNames[this.difficulty]
    }
  },
  methods: {
    attackLight() {
      if (this.isGameOver) return

      const damage = 10
      this.enemyHp -= damage
      this.enemyHp = Math.max(0, this.enemyHp)
      
      this.statusMessage = `Attaque légère : dégâts d'attaque fixe. (pas d'avis j'ai pas étudier la méta 🥱)`
      
      this.checkEnd()
      
      if (!this.isGameOver) {
        this.enemyTurn()
      }
    },

    attackHeavy() {
      if (this.isGameOver) return

      const damage = this.getRandomInt(0, 40)
      this.enemyHp -= damage
      this.enemyHp = Math.max(0, this.enemyHp)
      
      this.statusMessage = `Attaque lourde : gros dégâts mais aléatoires. (spam le t'inquiète pas 😉)`  
      this.checkEnd()  
      if (!this.isGameOver) {
        this.enemyTurn()
      }
    },
    heal() {
      if (this.isGameOver) return

      const healing = this.getRandomInt(15, 35)
      this.playerHp += healing
      this.playerHp = Math.min(this.playerMaxHp, this.playerHp)
      
      this.statusMessage = `Soin : soigne mais ne protège pas. (donc spam le pas)`
      
      this.checkEnd()
      
      if (!this.isGameOver) {
        this.enemyTurn()
      }
    },
    enemyTurn() {
      const difficultyMultipliers = {
        facile: 0.7,
        normal: 1.0,
        difficile: 1.4
      }
      const multiplier = difficultyMultipliers[this.difficulty]
      const baseDamage = this.getRandomInt(10, 30)
      const damage = Math.round(baseDamage * multiplier)
      
      this.playerHp -= damage
      this.playerHp = Math.max(0, this.playerHp)
      
      const previousMessage = this.statusMessage
      this.statusMessage = `${previousMessage}
→ ${this.enemyName} riposte pour ${damage} dégâts !`
      
      this.checkEnd()
    },
    checkEnd() {
      if (this.playerHp <= 0) {
        this.isGameOver = true
        this.losses++
        this.statusMessage = `Pire chevalier de l'histoire, ${this.enemyName} t'a détruit c'était à sens unique ! Ne ressaye pas, tu ne possède pas les capacité requise`
      }
      
      if (this.enemyHp <= 0) {
        this.isGameOver = true
        this.wins++
        this.statusMessage = `GG tu est victorieux ! ${this.enemyName} le malandrin est vaincu !`
      }
    },
    resetGame() {
      this.playerHp = 100
      this.enemyHp = 100
      this.statusMessage = 'Le combat commence ! À toi de jouer.'
      this.isGameOver = false
    },
    setDifficulty(level) {
      this.difficulty = level
    },
    getRandomInt(min, max) {
      return Math.floor(Math.random() * (max - min + 1)) + min
    }
  }
}
</script>

<style>
@import url('https://fonts.googleapis.com/css2?family=Cinzel:wght@600;800&family=Crimson+Text:wght@400;600&display=swap');

* {
  margin: 0;
  padding: 0;
  box-sizing: border-box;
}

:root {
  --bg-dark: #1a1410;
  --bg-medium: #2d2419;
  --bg-light: #3d3226;
  --accent-gold: #d4af37;
  --accent-red: #c41e3a;
  --accent-green: #2d8659;
  --accent-blue: #4a7ba7;
  --text-light: #f5f1e8;
  --text-dim: #b8a88a;
  --shadow: rgba(0, 0, 0, 0.5);
}

body {
  font-family: 'Crimson Text', serif;
  background: linear-gradient(135deg, var(--bg-dark) 0%, var(--bg-medium) 100%);
  color: var(--text-light);
  min-height: 100vh;
  display: flex;
  align-items: center;
  justify-content: center;
  padding: 10px;
  background-attachment: fixed;
  overflow: hidden;
}

#app {
  width: 100%;
  max-width: 1400px;
  height: 100vh;
  display: flex;
  align-items: center;
  justify-content: center;
}

.game-container {
  background: linear-gradient(145deg, rgba(45, 36, 25, 0.95), rgba(29, 20, 16, 0.95));
  border: 3px solid var(--accent-gold);
  border-radius: 16px;
  padding: 20px 30px;
  box-shadow: 
    0 20px 60px var(--shadow),
    inset 0 1px 0 rgba(212, 175, 55, 0.3);
  backdrop-filter: blur(10px);
  width: 100%;
  max-height: 95vh;
  overflow: hidden;
}

.game-title {
  font-family: 'Cinzel', serif;
  font-size: 2.2rem;
  font-weight: 800;
  text-align: center;
  color: var(--accent-gold);
  text-shadow: 
    0 0 20px rgba(212, 175, 55, 0.5),
    0 2px 4px rgba(0, 0, 0, 0.8);
  margin-bottom: 4px;
  letter-spacing: 2px;
}

.game-subtitle {
  text-align: center;
  color: var(--text-dim);
  font-size: 0.85rem;
  margin-bottom: 20px;
  font-style: italic;
}

.main-content {
  display: flex;
  gap: 25px;
  height: calc(95vh - 120px);
}

.left-section {
  flex: 0 0 400px;
  display: flex;
  flex-direction: column;
  gap: 20px;
}

.right-section {
  flex: 1;
  display: flex;
  flex-direction: column;
  gap: 15px;
  justify-content: space-between;
}

.game-controls {
  background: rgba(61, 50, 38, 0.5);
  border: 1px solid rgba(212, 175, 55, 0.3);
  border-radius: 12px;
  padding: 15px;
}

.difficulty-section {
  display: flex;
  align-items: center;
  gap: 10px;
  margin-bottom: 12px;
  flex-wrap: wrap;
}

.difficulty-label {
  font-weight: 600;
  color: var(--accent-gold);
  font-size: 1rem;
}

.difficulty-section button {
  background: rgba(45, 36, 25, 0.8);
  border: 2px solid rgba(212, 175, 55, 0.4);
  color: var(--text-dim);
  padding: 6px 14px;
  border-radius: 8px;
  cursor: pointer;
  font-family: 'Crimson Text', serif;
  font-size: 0.95rem;
  font-weight: 600;
  transition: all 0.3s ease;
}

.difficulty-section button:hover:not(:disabled) {
  background: rgba(61, 50, 38, 0.9);
  border-color: var(--accent-gold);
  color: var(--text-light);
  transform: translateY(-2px);
}

.difficulty-section button.active {
  background: var(--accent-gold);
  color: var(--bg-dark);
  border-color: var(--accent-gold);
  box-shadow: 0 0 15px rgba(212, 175, 55, 0.4);
}

.difficulty-section button:disabled {
  opacity: 0.5;
  cursor: not-allowed;
}

.reset-button {
  width: 100%;
  background: linear-gradient(135deg, var(--accent-blue), #3a5f8a);
  border: 2px solid rgba(74, 123, 167, 0.6);
  color: var(--text-light);
  padding: 10px 20px;
  border-radius: 10px;
  font-family: 'Cinzel', serif;
  font-size: 1.1rem;
  font-weight: 600;
  cursor: pointer;
  transition: all 0.3s ease;
  box-shadow: 0 4px 12px rgba(74, 123, 167, 0.3);
  letter-spacing: 1px;
}

.reset-button:hover {
  background: linear-gradient(135deg, #5a8bbf, var(--accent-blue));
  transform: translateY(-2px);
  box-shadow: 0 6px 20px rgba(74, 123, 167, 0.5);
}

.reset-button:active {
  transform: translateY(0);
}

@media (max-width: 1024px) {
  .main-content {
    flex-direction: column;
    height: auto;
  }
  
  .left-section {
    flex: none;
    width: 100%;
  }
}
</style>