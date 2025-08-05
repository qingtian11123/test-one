<template>
	<view v-if="false"></view>
</template>

<script>
	export default {
		name: 'MathCalcProcessor',
		props: {
			operand1: {
				type: Number,
				required: true
			},
			operand2: {
				type: Number,
				required: true
			},
			operation: {
				type: String,
				required: true,
				validator: (value) => ['+', '-', '×', '÷', null].includes(value)
			}
		},
		computed: {
			result() {
				switch (this.operation) {
					case '+':
						return this.operand1 + this.operand2;
					case '-':
						return this.operand1 - this.operand2;
					case '×':
						return this.operand1 * this.operand2;
					case '÷':
						return this.operand2 !== 0 ? (this.operand1 / this.operand2) : 0;
					case null:
						return this.operand1; // 修正：添加this.
					default:
						return NaN;
				}
			},
			// 新增：运算符符号计算属性
			operatorSymbol() {
				return this.operation; // 直接返回运算符符号
			}
		},
		watch: {
			// 当计算结果变化时自动触发事件
			result(newVal) {
				this.$emit('calculated', {
					operand1: this.operand1,
					operand2: this.operand2,
					operation: this.operation,
					operatorSymbol: this.operatorSymbol,
					result: newVal
				});
			}
		},
		// 立即触发一次计算
		created() {
			this.$emit('calculated', {
				operand1: this.operand1,
				operand2: this.operand2,
				operation: this.operation,
				operatorSymbol: this.operatorSymbol,
				result: this.result
			});
		}
	}
</script>

<style scoped>
</style>