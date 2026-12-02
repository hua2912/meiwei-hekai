<template>
	<view class="order-page">
		<view class="header">
			<text class="page-title">历史账单</text>
			<view class="stats-row">
				<view class="stat-card primary">
					<text class="stat-value green">¥{{ totalSpent.toFixed(2) }}</text>
					<text class="stat-label">本月消费</text>
				</view>
				<view class="stat-card">
					<text class="stat-value">{{ completedCount }}</text>
					<text class="stat-label">完成订单</text>
				</view>
				<view class="stat-card">
					<text class="stat-value">{{ avgSpent }}</text>
					<text class="stat-label">人均消费</text>
				</view>
			</view>
			<view class="filter-tabs">
				<view v-for="t in tabs" :key="t" class="filter-item" :class="{ active: tab === t }" @click="tab = t"><text>{{ t }}</text></view>
			</view>
		</view>

		<scroll-view scroll-y class="order-list">
			<view v-for="order in filteredOrders" :key="order.id" class="order-card">
				<view class="order-header" @click="toggleExpand(order.id)">
					<view class="oh-left">
						<view class="oh-canteen-row">
							<text class="oh-canteen">{{ order.canteen }}</text>
							<text class="oh-mode" :class="order.mode === '堂食' ? 'mode-dine' : 'mode-pack'">
								{{ order.mode }}{{ order.tableNo ? ' · ' + order.tableNo : '' }}
							</text>
						</view>
						<text class="oh-meta">{{ order.date }} {{ order.time }} · {{ order.id }}</text>
					</view>
					<view class="oh-right">
						<text class="oh-status" :style="{ color: statusMap[order.status].color }">
							{{ statusMap[order.status].icon }} {{ statusMap[order.status].label }}
						</text>
						<text class="oh-arrow" :class="{ expanded: expandedId === order.id }">›</text>
					</view>
				</view>
				<view class="order-preview">
					<text class="op-items">{{ order.items.map(i => i.name + '×' + i.qty).join('、') }}</text>
					<text class="op-total">¥{{ order.total.toFixed(2) }}</text>
				</view>
				<view v-if="expandedId === order.id" class="order-detail">
					<view v-for="(item, idx) in order.items" :key="idx" class="od-row">
						<text>{{ item.name }} × {{ item.qty }}</text>
						<text>¥{{ (item.price * item.qty).toFixed(2) }}</text>
					</view>
					<view class="od-row od-pack">
						<text>打包费</text>
						<text>{{ order.mode === '打包' ? '¥' + (order.items.length * 0.5).toFixed(2) : '¥0.00' }}</text>
					</view>
					<view class="od-divider"></view>
					<view class="od-row od-total-row">
						<text>合计</text>
						<text class="od-total-price">¥{{ order.total.toFixed(2) }}</text>
					</view>
					<view v-if="order.status === 'completed'" class="reorder-btn"><text>🔄 再来一单</text></view>
				</view>
			</view>
		</scroll-view>
	</view>
</template>

<script>
export default {
	data() {
		return {
			tabs: ["全部", "堂食", "打包"],
			tab: "全部",
			expandedId: null,
			orders: [
				{ id: "NO20241201001", date: "今天", time: "12:03", mode: "堂食", status: "completed", canteen: "东区学生食堂", tableNo: "A-12", items: [{ name: "扬州炒饭", qty: 1, price: 12 }, { name: "鲜肉小笼包", qty: 1, price: 10 }], total: 22 },
				{ id: "NO20241130002", date: "昨天", time: "18:45", mode: "打包", status: "completed", canteen: "东区学生食堂", items: [{ name: "牛肉拉面", qty: 1, price: 16 }, { name: "猪肉水饺", qty: 1, price: 11 }], total: 27.5 },
				{ id: "NO20241129003", date: "11月29日", time: "11:30", mode: "堂食", status: "completed", canteen: "西区学生食堂", tableNo: "B-05", items: [{ name: "红烧肉盖饭", qty: 1, price: 15 }, { name: "骨汤细面", qty: 1, price: 13 }], total: 28 },
				{ id: "NO20241128004", date: "11月28日", time: "19:10", mode: "堂食", status: "cancelled", canteen: "东区学生食堂", tableNo: "C-08", items: [{ name: "番茄鸡蛋面", qty: 2, price: 12 }], total: 24 },
				{ id: "NO20241127005", date: "11月27日", time: "12:22", mode: "打包", status: "completed", canteen: "南区学生食堂", items: [{ name: "虾仁炒饭", qty: 1, price: 18 }, { name: "鲜肉小笼包", qty: 2, price: 10 }], total: 38.5 }
			],
			statusMap: { completed: { label: "已完成", color: "#07C160", icon: "✓" }, pending: { label: "进行中", color: "#fa8c16", icon: "⏳" }, cancelled: { label: "已取消", color: "#999", icon: "✕" } }
		};
	},
	computed: {
		filteredOrders() { return this.orders.filter(o => this.tab === "全部" || o.mode === this.tab); },
		totalSpent() { return this.orders.filter(o => o.status === "completed").reduce((s, o) => s + o.total, 0); },
		completedCount() { return this.orders.filter(o => o.status === "completed").length; },
		avgSpent() { const c = Math.max(1, this.completedCount); return (this.totalSpent / c).toFixed(1); }
	},
	methods: {
		toggleExpand(id) { this.expandedId = this.expandedId === id ? null : id; }
	}
};
</script>

<style lang="scss" scoped>
.order-page { height: 100vh; display: flex; flex-direction: column; background: #f5f5f5; }
.header { background: #fff; padding: 24rpx 32rpx 0; box-shadow: 0 2rpx 8rpx rgba(0,0,0,.04); }
.page-title { font-size: 34rpx; font-weight: 500; color: #1a1a1a; margin-bottom: 24rpx; display: block; }
.stats-row { display: flex; gap: 24rpx; margin-bottom: 32rpx; }
.stat-card { flex: 1; border-radius: 24rpx; padding: 24rpx; text-align: center; background: #f5f5f5; }
.stat-card.primary { background: #f0faf5; }
.stat-value { font-size: 40rpx; font-weight: 500; color: #1a1a1a; display: block; }
.stat-value.green { color: #07C160; }
.stat-label { font-size: 22rpx; color: #999; margin-top: 4rpx; display: block; }
.filter-tabs { display: flex; gap: 48rpx; border-bottom: 2rpx solid #f0f0f0; }
.filter-item { font-size: 28rpx; color: #666; padding-bottom: 20rpx; transition: all .2s; }
.filter-item.active { color: #07C160; font-weight: 500; border-bottom: 4rpx solid #07C160; }

.order-list { flex: 1; padding: 20rpx 24rpx; }
.order-card { background: #fff; border-radius: 24rpx; overflow: hidden; margin-bottom: 20rpx; box-shadow: 0 2rpx 8rpx rgba(0,0,0,.04); }
.order-header { padding: 28rpx 32rpx 24rpx; display: flex; align-items: flex-start; justify-content: space-between; }
.oh-left { flex: 1; }
.oh-canteen-row { display: flex; align-items: center; gap: 16rpx; margin-bottom: 8rpx; }
.oh-canteen { font-size: 26rpx; font-weight: 500; color: #1a1a1a; }
.oh-mode { font-size: 20rpx; padding: 4rpx 16rpx; border-radius: 20rpx; }
.mode-dine { background: #e8f9f0; color: #07C160; }
.mode-pack { background: #fff7e6; color: #fa8c16; }
.oh-meta { font-size: 22rpx; color: #999; }
.oh-right { display: flex; align-items: center; gap: 12rpx; flex-shrink: 0; margin-left: 16rpx; }
.oh-status { font-size: 22rpx; }
.oh-arrow { font-size: 36rpx; color: #ccc; transition: transform .2s; }
.oh-arrow.expanded { transform: rotate(90deg); }
.order-preview { padding: 0 32rpx 24rpx; display: flex; justify-content: space-between; align-items: center; }
.op-items { font-size: 28rpx; color: #666; flex: 1; overflow: hidden; text-overflow: ellipsis; white-space: nowrap; }
.op-total { font-size: 30rpx; font-weight: 500; color: #1a1a1a; flex-shrink: 0; margin-left: 16rpx; }

.order-detail { border-top: 2rpx solid #f5f5f5; padding: 24rpx 32rpx 24rpx; }
.od-row { display: flex; justify-content: space-between; margin-bottom: 16rpx; font-size: 28rpx; color: #666; }
.od-pack { color: #999; }
.od-divider { border-top: 2rpx solid #f0f0f0; margin: 8rpx 0 16rpx; }
.od-total-row { font-weight: 500; }
.od-total-price { color: #07C160; }
.reorder-btn { margin-top: 24rpx; border: 2rpx solid #07C160; color: #07C160; padding: 20rpx; border-radius: 20rpx; text-align: center; font-size: 28rpx; }
</style>
