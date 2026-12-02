<template>
	<view class="profile-page">
		<!-- Header Banner -->
		<view class="header-banner">
			<view class="banner-circle c1"></view>
			<view class="banner-circle c2"></view>
			<view class="user-row">
				<view class="avatar"><text>🧑‍🎓</text></view>
				<view class="user-info">
					<view class="user-name-row">
						<text class="user-name">张同学</text>
						<text class="user-level" :style="{ color: levelColor }">{{ currentLevel.label }}</text>
					</view>
					<text class="user-detail">学号 · 20221234567</text>
					<text class="user-detail">计算机科学与技术学院 · 2022级</text>
				</view>
			</view>
		</view>

		<!-- Wallet Card -->
		<view class="wallet-card">
			<view class="wallet-header">
				<text class="wallet-label">账户余额</text>
				<text class="wallet-toggle" @click="walletVisible = !walletVisible">{{ walletVisible ? '隐藏' : '查看' }}</text>
			</view>
			<view class="wallet-amount">
				<text class="ws">¥</text>
				<text class="wv">{{ walletVisible ? '68.50' : '••••' }}</text>
			</view>
			<view class="wallet-actions">
				<view class="wa-btn primary"><text>充值</text></view>
				<view class="wa-btn outline"><text>明细</text></view>
			</view>
		</view>

		<!-- Points -->
		<view class="points-card">
			<view class="points-header">
				<view class="points-title"><text>⭐</text><text>我的积分</text></view>
				<text class="points-val">{{ currentPoints.toLocaleString() }} pts</text>
			</view>
			<view class="progress-bar"><view class="progress-fill" :style="{ width: progressWidth }"></view></view>
			<view class="progress-labels">
				<text>{{ currentLevel.label }}（{{ currentPoints.toLocaleString() }}）</text>
				<text>距{{ nextLevel.label }}还差 {{ needPoints.toLocaleString() }} pts</text>
			</view>
		</view>

		<!-- Quick Stats -->
		<view class="quick-stats">
			<view class="qs-item">
				<text class="qs-value">¥1,286</text>
				<text class="qs-label">累计消费</text>
			</view>
			<view class="qs-divider"></view>
			<view class="qs-item">
				<text class="qs-value">87次</text>
				<text class="qs-label">消费次数</text>
			</view>
			<view class="qs-divider"></view>
			<view class="qs-item">
				<text class="qs-value">12个</text>
				<text class="qs-label">收藏菜品</text>
			</view>
		</view>

		<!-- Menu Groups -->
		<view class="menu-groups">
			<view class="mg-card">
				<view class="mg-item"><view class="mg-icon" style="background:#f0faf5;"><text style="color:#07C160;">💰</text></view><text class="mg-label">钱包余额</text><text class="mg-value">¥68.50</text><text class="mg-arrow">›</text></view>
				<view class="mg-item"><view class="mg-icon" style="background:#f0f5ff;"><text style="color:#1677ff;">💳</text></view><text class="mg-label">充值记录</text><text class="mg-arrow">›</text></view>
				<view class="mg-item"><view class="mg-icon" style="background:#fff7e6;"><text style="color:#fa8c16;">⭐</text></view><text class="mg-label">积分</text><text class="mg-value">1,280 pts</text><text class="mg-arrow">›</text></view>
			</view>

			<view class="mg-card">
				<text class="mg-section-title">优惠</text>
				<view class="mg-item"><view class="mg-icon" style="background:#fff1f0;"><text style="color:#f5222d;">🎁</text></view><text class="mg-label">我的优惠券</text><text class="mg-value">3张可用</text><text class="mg-arrow">›</text></view>
				<view class="mg-item"><view class="mg-icon" style="background:#f9f0ff;"><text style="color:#722ed1;">👑</text></view><text class="mg-label">会员特权</text><text class="mg-arrow">›</text></view>
			</view>

			<view class="mg-card">
				<text class="mg-section-title">设置</text>
				<view class="mg-item"><view class="mg-icon" style="background:#fff7e6;"><text style="color:#fa8c16;">🔔</text></view><text class="mg-label">消息通知</text><text class="mg-arrow">›</text></view>
				<view class="mg-item"><view class="mg-icon" style="background:#f0f5ff;"><text style="color:#1677ff;">🛡️</text></view><text class="mg-label">隐私设置</text><text class="mg-arrow">›</text></view>
				<view class="mg-item"><view class="mg-icon" style="background:#f0faf5;"><text style="color:#07C160;">💬</text></view><text class="mg-label">帮助与反馈</text><text class="mg-arrow">›</text></view>
				<view class="mg-item"><view class="mg-icon" style="background:#f5f5f5;"><text style="color:#999;">ℹ️</text></view><text class="mg-label">关于我们</text><text class="mg-arrow">›</text></view>
			</view>

			<view class="mg-card"><view class="logout-btn"><text>🚪</text><text>退出登录</text></view></view>
		</view>
	</view>
</template>

<script>
export default {
	data() {
		return {
			walletVisible: false,
			currentPoints: 1280,
			levels: [
				{ label: "普通会员", min: 0, max: 500, color: "#999" },
				{ label: "银卡会员", min: 500, max: 2000, color: "#8c8c8c" },
				{ label: "金卡会员", min: 2000, max: 5000, color: "#fa8c16" },
				{ label: "铂金会员", min: 5000, max: 10000, color: "#722ed1" }
			]
		};
	},
	computed: {
		currentLevel() { return this.levels[1]; },
		nextLevel() { return this.levels[2]; },
		levelColor() { return this.currentLevel.color === "#999" ? "#fff" : this.currentLevel.color; },
		progressWidth() {
			const lv = this.currentLevel;
			const pct = ((this.currentPoints - lv.min) / (lv.max - lv.min)) * 100;
			return Math.min(pct, 100) + '%';
		},
		needPoints() { return this.currentLevel.max - this.currentPoints; }
	}
};
</script>

<style lang="scss" scoped>
.profile-page { height: 100vh; display: flex; flex-direction: column; background: #f5f5f5; overflow-y: auto; }
.header-banner { background: #07C160; padding: 48rpx 32rpx 120rpx; position: relative; overflow: hidden; }
.banner-circle { position: absolute; border-radius: 50%; background: rgba(255,255,255,.1); }
.c1 { width: 320rpx; height: 320rpx; top: -80rpx; right: -80rpx; }
.c2 { width: 224rpx; height: 224rpx; bottom: -56rpx; left: -64rpx; background: rgba(255,255,255,.05); }
.user-row { display: flex; align-items: center; gap: 32rpx; position: relative; z-index: 10; }
.avatar { width: 128rpx; height: 128rpx; border-radius: 24rpx; background: #fff; display: flex; align-items: center; justify-content: center; box-shadow: 0 4rpx 16rpx rgba(0,0,0,.1); flex-shrink: 0; font-size: 56rpx; }
.user-name-row { display: flex; align-items: center; gap: 16rpx; margin-bottom: 8rpx; }
.user-name { font-size: 36rpx; font-weight: 500; color: #fff; }
.user-level { font-size: 20rpx; padding: 4rpx 16rpx; border-radius: 20rpx; border: 2rpx solid rgba(255,255,255,.4); }
.user-detail { font-size: 24rpx; color: rgba(255,255,255,.7); display: block; margin-top: 4rpx; }

.wallet-card { margin: -96rpx 24rpx 0; background: #fff; border-radius: 24rpx; padding: 32rpx; box-shadow: 0 8rpx 32rpx rgba(0,0,0,.08); position: relative; z-index: 10; }
.wallet-header { display: flex; justify-content: space-between; align-items: center; margin-bottom: 24rpx; }
.wallet-label { font-size: 28rpx; color: #666; }
.wallet-toggle { font-size: 24rpx; color: #07C160; }
.wallet-amount { margin-bottom: 24rpx; display: flex; align-items: flex-end; gap: 4rpx; }
.ws { font-size: 28rpx; color: #1a1a1a; }
.wv { font-size: 60rpx; font-weight: 500; color: #1a1a1a; }
.wallet-actions { display: flex; gap: 16rpx; }
.wa-btn { flex: 1; padding: 20rpx 0; border-radius: 20rpx; text-align: center; font-size: 28rpx; font-weight: 500; }
.wa-btn.primary { background: #07C160; color: #fff; }
.wa-btn.outline { border: 2rpx solid #07C160; color: #07C160; }

.points-card { margin: 24rpx 24rpx 0; background: #fff; border-radius: 24rpx; padding: 32rpx; box-shadow: 0 2rpx 8rpx rgba(0,0,0,.04); }
.points-header { display: flex; justify-content: space-between; align-items: center; margin-bottom: 16rpx; }
.points-title { display: flex; align-items: center; gap: 16rpx; font-size: 28rpx; font-weight: 500; }
.points-val { font-size: 28rpx; font-weight: 500; color: #07C160; }
.progress-bar { height: 12rpx; background: #f0f0f0; border-radius: 12rpx; margin-bottom: 12rpx; }
.progress-fill { height: 100%; background: linear-gradient(90deg, #07C160, #05a050); border-radius: 12rpx; transition: width .3s; }
.progress-labels { display: flex; justify-content: space-between; font-size: 22rpx; color: #999; }

.quick-stats { margin: 24rpx 24rpx 0; background: #fff; border-radius: 24rpx; padding: 32rpx 16rpx; display: flex; align-items: center; box-shadow: 0 2rpx 8rpx rgba(0,0,0,.04); }
.qs-item { flex: 1; text-align: center; }
.qs-value { font-size: 32rpx; font-weight: 500; color: #1a1a1a; display: block; }
.qs-label { font-size: 22rpx; color: #999; margin-top: 4rpx; display: block; }
.qs-divider { width: 2rpx; height: 48rpx; background: #f0f0f0; }

.menu-groups { padding: 24rpx 24rpx 48rpx; display: flex; flex-direction: column; gap: 24rpx; }
.mg-card { background: #fff; border-radius: 24rpx; overflow: hidden; box-shadow: 0 2rpx 8rpx rgba(0,0,0,.04); }
.mg-section-title { padding: 24rpx 32rpx 0; font-size: 24rpx; color: #999; font-weight: 500; display: block; }
.mg-item { display: flex; align-items: center; padding: 28rpx 32rpx; gap: 24rpx; }
.mg-item:not(:last-child)::after { content: ''; position: absolute; bottom: 0; left: 88rpx; right: 32rpx; height: 2rpx; background: #f8f8f8; }
.mg-icon { width: 64rpx; height: 64rpx; border-radius: 16rpx; display: flex; align-items: center; justify-content: center; flex-shrink: 0; font-size: 32rpx; }
.mg-label { flex: 1; font-size: 28rpx; color: #1a1a1a; }
.mg-value { font-size: 28rpx; color: #07C160; margin-right: 8rpx; }
.mg-arrow { font-size: 36rpx; color: #ccc; }
.logout-btn { display: flex; align-items: center; justify-content: center; gap: 16rpx; padding: 28rpx 0; color: #f5222d; font-size: 28rpx; font-weight: 500; }
</style>
