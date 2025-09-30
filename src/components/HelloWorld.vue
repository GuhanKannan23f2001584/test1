<template>
  <div class="game">
    <h1>Tic Tac Toe</h1>
    <div class="status">{{ gameStatus }}</div>
    <div class="board">
      <div 
        v-for="(cell, index) in board" 
        :key="index" 
        class="cell"
        :class="{ 'x': cell === 'X', 'o': cell === 'O' }"
        @click="makeMove(index)"
      >
        {{ cell }}
      </div>
    </div>
    <button @click="resetGame" class="reset-btn">New Game</button>
  </div>
</template>

<script>
export default {
  data() {
    return {
      board: Array(9).fill(''),
      currentPlayer: 'X',
      winner: null,
      isGameOver: false,
      winCombos: [
        [0, 1, 2], [3, 4, 5], [6, 7, 8], // Rows
        [0, 3, 6], [1, 4, 7], [2, 5, 8], // Columns
        [0, 4, 8], [2, 4, 6] // Diagonals
      ]
    }
  },
  computed: {
    gameStatus() {
      if (this.winner) return `Player ${this.winner} wins!`
      if (this.isGameOver) return "Game is a draw!"
      return `Current Player: ${this.currentPlayer}`
    }
  },
  methods: {
    makeMove(index) {
      if (this.board[index] || this.isGameOver) return
      
      // Update board
      this.board[index] = this.currentPlayer

      this.board
      
      // Check win
      if (this.checkWin()) {
        this.winner = this.currentPlayer
        this.isGameOver = true
        return
      }
      
      // Check draw
      if (!this.board.includes('')) {
        this.isGameOver = true
        return
      }
      
      // Switch player
      this.currentPlayer = this.currentPlayer === 'X' ? 'O' : 'X'
    },
    checkWin() {
      return this.winCombos.some(combo => {
        return combo.every(index => 
          this.board[index] === this.currentPlayer
        )
      })
    },
    resetGame() {
      this.board = Array(9).fill('')
      this.currentPlayer = 'X'
      this.winner = null
      this.isGameOver = false
    }
  }
}
</script>

<style>
.game {
  max-width: 400px;
  margin: 20px auto;
  text-align: center;
}

.board {
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  gap: 10px;
  margin: 20px 0;
}

.cell {
  height: 100px;
  background: #fff;
  border: 2px solid #333;
  border-radius: 5px;
  display: flex;
  align-items: center;
  justify-content: center;
  font-size: 40px;
  cursor: pointer;
  transition: background 0.3s;
}

.cell:hover {
  background: #f0f0f0;
}

.x { color: #ff4757; }
.o { color: #2ed573; }

.status {
  margin: 20px 0;
  font-size: 24px;
  font-weight: bold;
}

.reset-btn {
  padding: 10px 20px;
  font-size: 16px;
  background: #3498db;
  color: white;
  border: none;
  border-radius: 5px;
  cursor: pointer;
}
</style>
