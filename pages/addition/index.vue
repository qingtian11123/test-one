<template>
	<view class="calculator-container">

		<MathCalcProcessor :operand1="parseFloat(currentInput)" :operand2="parseFloat(previousInput)"
			:operation="operation" @calculated="handleCalculated" />


		<!-- 显示屏 -->
		<view class="display ">
			<text :class="isCalculated ? 'formula' : 'result'">{{ displayFormula }}</text>
			<text :class="isCalculated ? 'result' : 'formula'">{{ currentDisplay }}</text>
		</view>

		<!-- 按键区 -->
		<view class="keypad">
			<view class="row">
				<button class="btn number" @click="inputNumber('7')">7</button>
				<button class="btn number" @click="inputNumber('8')">8</button>
				<button class="btn number" @click="inputNumber('9')">9</button>
				<button class="btn operator" @click="backspace">
					<i class="iconfont icon-jisuanqishanchu"></i>
				</button>
			</view>
			<view class="row">
				<button class="btn number" @click="inputNumber('4')">4</button>
				<button class="btn number" @click="inputNumber('5')">5</button>
				<button class="btn number" @click="inputNumber('6')">6</button>
				<button class="btn operator" @click="inputOperator('-')">-</button>
			</view>
			<view class="row">
				<button class="btn number" @click="inputNumber('1')">1</button>
				<button class="btn number" @click="inputNumber('2')">2</button>
				<button class="btn number" @click="inputNumber('3')">3</button>
				<button class="btn operator" @click="inputOperator('+')">+</button>
			</view>
			<view class="row">
				<button class="btn number" @click="inputNumber('0')">0</button>
				<button class="btn number" @click="inputDecimal">.</button>
				<button class="btn operator equal" @click="calculateResult">=</button>
			</view>
		</view>
	</view>
</template>

<script>
	import MathCalcProcessor from '../../components/MathCalc.vue'
	export default {
		components: {
			MathCalcProcessor
		},
		data() {
			return {
				currentInput: '0',
				previousInput: '0',
				operation: null, // 无操作符
				displayFormula: '0', // 公式区显示"0"
				currentDisplay: 0,
				swit: '0',
				isCalculated: false, // 控制是否已计算完成
			}
		},
		computed: {

		},
		methods: {
			// 数字输入处理
			inputNumber(num) {
				// 如果刚计算完，开始新的计算
				if (this.isCalculated) {
					this.isCalculated = false
					this.currentInput = '0'
					this.previousInput = '0'
					this.displayFormula = '0'
					this.currentDisplay = 0
				}

				if (this.swit == '1') {
					if (this.previousInput == '0') {
						this.previousInput = num
					} else {
						this.previousInput += num
					}
				}

				if (this.swit === '0') {
					if (this.currentInput == '0') {
						this.currentInput = num
					} else {
						this.currentInput += num
					}
				}

				this.updateFormula()
			},

			// 小数点输入处理
			inputDecimal() {
				if (this.swit === '1') {
					// 当前在输入第二个数
					if (this.previousInput === '0') {
						this.previousInput = '0.'
					} else if (!this.previousInput.includes('.')) {
						this.previousInput += '.'
					}
				} else {
					// 当前在输入第一个数
					if (this.currentInput === '0') {
						this.currentInput = '0.'
					} else if (!this.currentInput.includes('.')) {
						this.currentInput += '.'
					}
				}
				this.updateFormula()
			},

			// 运算符处理
			inputOperator(op) {
				// 如果刚计算完，使用当前结果作为第一个数
				if (this.isCalculated) {
					this.isCalculated = false
					this.currentInput = this.currentDisplay.toString()
					this.previousInput = '0'
					this.displayFormula = this.currentInput
				}

				this.operation = op
				this.swit = '1'
				this.updateFormula()
			},

			// 处理组件计算事件
			handleCalculated(data) {
				// 可以在这里处理组件返回的计算结果
				console.log('组件计算结果:', data)

				this.currentDisplay = data.result

			},

			// 退格功能
			backspace() {
				// 如果处于已计算状态，不允许退格
				if (this.isCalculated) {
					return
				}

				if (this.swit === '1') {
					// 当前在输入第二个数
					if (this.previousInput.length > 1) {
						this.previousInput = this.previousInput.slice(0, -1)
					} else {
						this.previousInput = '0'
					}
				} else {
					// 当前在输入第一个数
					if (this.currentInput.length > 1) {
						this.currentInput = this.currentInput.slice(0, -1)
					} else {
						this.currentInput = '0'
					}
				}
				this.updateFormula()
			},

			// 计算结果
			calculateResult() {
				if (!this.operation) return
				
				const a = parseFloat(this.currentInput)
				const b = parseFloat(this.previousInput)
				let result

				switch (this.operation) {
					case '+':
						result = a + b
						break
					case '-':
						result = a - b
						break
					default:
						return
				}

				this.displayFormula = `${this.currentInput} ${this.operation} ${this.previousInput} =`
				this.currentDisplay = result
				this.currentInput = result.toString()
				this.previousInput = '0'
				this.operation = null
				this.swit = '0'
				this.isCalculated = true
			},
			// 更新公式显示
			updateFormula() {
				if (this.operation != null && this.swit == '1') {
					this.displayFormula = `${this.currentInput} ${this.operation} ${this.previousInput}`
				} else {
					this.displayFormula = this.currentInput
				}
			},
		}
	}
</script>

<style scoped src="../../../styles/calculator.css"></style>