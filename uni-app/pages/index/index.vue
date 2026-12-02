<template>
	<view class="home-page">
		<!-- Header -->
		<view class="header">
			<view class="header-top">
				<view class="canteen-selector" @click="canteenPickerOpen = true">
					<text class="canteen-label">当前食堂</text>
					<view class="canteen-name-row">
						<text class="canteen-name">{{ currentCanteen.name }}</text>
						<text class="arrow-icon" :class="{ rotated: canteenPickerOpen }">▼</text>
					</view>
				</view>
				<view class="header-actions">
					<text class="canteen-tag" :style="{ backgroundColor: currentCanteen.tagColor + '18', color: currentCanteen.tagColor }">{{ currentCanteen.tag }}</text>
					<view class="notify-btn"><text>🔔</text></view>
				</view>
			</view>

			<!-- Mode Toggle -->
			<view class="mode-toggle">
				<view class="mode-item" :class="{ active: mode === 'dine-in' }" @click="mode = 'dine-in'"><text>堂食</text></view>
				<view class="mode-item" :class="{ active: mode === 'takeout' }" @click="mode = 'takeout'"><text>打包</text></view>
			</view>

			<!-- Search Bar -->
			<view class="search-bar">
				<text class="search-icon">🔍</text>
				<input class="search-input" type="text" v-model="searchText" :placeholder="'搜索' + currentCanteen.name + '菜品...'" placeholder-style="color:#bbb;" />
			</view>

			<!-- Category Tabs -->
			<scroll-view scroll-x class="category-tabs" enhanced show-scrollbar="false">
				<view v-for="cat in categories" :key="cat" class="tab-item" :class="{ active: category === cat }" @click="category = cat"><text>{{ cat }}</text></view>
			</scroll-view>
		</view>

		<!-- Info Banner -->
		<view v-if="mode === 'takeout'" class="info-banner takeout-banner">
			<text>📦</text>
			<text class="banner-text">打包模式：另收打包费 ¥0.5/份</text>
		</view>
		<view v-else class="info-banner dinein-banner">
			<view class="banner-item"><text>📍</text><text>{{ currentCanteen.floors }}</text></view>
			<view class="banner-divider"></view>
			<view class="banner-item"><text>🕐</text><text>{{ currentCanteen.hours }}</text></view>
		</view>

		<!-- Menu List -->
		<scroll-view scroll-y class="menu-list" :style="{ paddingBottom: totalQty > 0 ? '200rpx' : '40rpx' }">
			<view v-if="filteredMenus.length === 0" class="empty-state">
				<text class="empty-icon">🍽️</text>
				<text class="empty-text">暂无相关菜品</text>
			</view>
			<view v-for="item in filteredMenus" :key="item.id" class="menu-card">
				<image :src="item.img" class="menu-img" mode="aspectFill" />
				<view class="menu-info">
					<text class="menu-name">{{ item.name }}</text>
					<text class="menu-desc">{{ item.desc }}</text>
					<text class="menu-sales">月售 {{ item.sales }} 份</text>
					<view class="menu-bottom">
						<view class="menu-price">
							<text class="price-symbol">¥</text>
							<text class="price-value">{{ item.price }}</text>
						</view>
						<view class="qty-control">
							<view v-if="getQty(item.id) > 0" class="btn-minus" @click="removeFromCart(item.id)"><text>−</text></view>
							<text v-if="getQty(item.id) > 0" class="qty-num">{{ getQty(item.id) }}</text>
							<view class="btn-plus" @click="addToCart(item)"><text>+</text></view>
						</view>
					</view>
				</view>
			</view>
		</scroll-view>

		<!-- Cart Bar -->
		<view v-if="totalQty > 0" class="cart-bar">
			<view class="cart-bar-inner">
				<view class="cart-icon-wrap" @click="cartOpen = true">
					<text class="cart-icon-text">🛒</text>
					<text class="cart-badge">{{ totalQty }}</text>
				</view>
				<view class="cart-info">
					<view class="cart-price">
						<text class="price-symbol">¥</text>
						<text class="price-value">{{ totalPrice.toFixed(2) }}</text>
					</view>
					<text class="cart-canteen">{{ currentCanteen.name }}</text>
				</view>
				<view class="cart-checkout-btn"><text>去结算</text></view>
			</view>
		</view>

		<!-- Canteen Picker -->
		<view v-if="canteenPickerOpen" class="overlay" @click="canteenPickerOpen = false"></view>
		<view v-if="canteenPickerOpen" class="sheet">
			<view class="sheet-handle"><view class="handle-bar"></view></view>
			<view class="sheet-body">
				<text class="sheet-title">选择食堂</text>
				<view v-for="c in canteens" :key="c.id" class="canteen-item" :class="{ active: c.id === canteenId }" @click="selectCanteen(c.id)">
					<view class="ci-icon" :style="{ backgroundColor: c.tagColor + '18' }"><text>🏫</text></view>
					<view class="ci-info">
						<view class="ci-name-row">
							<text class="ci-name" :class="{ active: c.id === canteenId }">{{ c.name }}</text>
							<text class="ci-tag" :style="{ backgroundColor: c.tagColor + '18', color: c.tagColor }">{{ c.tag }}</text>
						</view>
						<view class="ci-details">
							<text>📍 {{ c.floors }}</text>
							<text>🕐 {{ c.hours }}</text>
						</view>
					</view>
					<text v-if="c.id === canteenId" class="check-icon">✓</text>
				</view>
			</view>
		</view>

		<!-- Cart Drawer -->
		<view v-if="cartOpen" class="overlay" @click="cartOpen = false"></view>
		<view v-if="cartOpen" class="sheet cart-sheet">
			<view class="cart-sheet-header">
				<view class="csh-left">
					<text class="csh-title">购物车</text>
					<text class="csh-canteen">{{ currentCanteen.name }}</text>
				</view>
				<text class="csh-clear" @click="clearCart">清空</text>
			</view>
			<scroll-view scroll-y class="cart-items-list">
				<view v-for="item in cart" :key="item.id" class="cart-item-row">
					<image :src="item.img" class="cir-img" mode="aspectFill" />
					<view class="cir-info">
						<text class="cir-name">{{ item.name }}</text>
						<text class="cir-price">¥{{ item.price }}</text>
					</view>
					<view class="cir-qty">
						<view class="bns" @click="removeFromCart(item.id)"><text class="opsign">−</text></view>
						<text class="qn">{{ item.qty }}</text>
						<view class="bps" @click="addToCart(item)"><text class="opsign">+</text></view>
					</view>
				</view>
			</scroll-view>
			<view class="cart-sheet-footer">
				<view class="csf-total">
					<text>合计</text>
					<text class="csf-price">¥{{ totalPrice.toFixed(2) }}</text>
				</view>
				<view class="csf-submit"><text>去结算（{{ totalQty }}件）</text></view>
			</view>
		</view>
	</view>
</template>

<script>
export default {
	data() {
		return {
			canteens: [
				{ id: "n1", name: "北1楼食堂", floors: "1-3层", hours: "07:00 - 20:30", tag: "人气最旺", tagColor: "#f5222d" },
				{ id: "n2", name: "北2楼食堂", floors: "1-2层", hours: "07:30 - 20:00", tag: "特色面食", tagColor: "#fa8c16" },
				{ id: "s1", name: "南1楼食堂", floors: "1-4层", hours: "06:30 - 21:00", tag: "品类最全", tagColor: "#07C160" },
				{ id: "s2", name: "南2楼食堂", floors: "1-2层", hours: "08:00 - 19:30", tag: "实惠优选", tagColor: "#1677ff" }
			],
			allMenus: {
				n1: [
					{ id: 1, name: "扬州炒饭", desc: "精选东北大米，配料丰富香气四溢", price: 12, img: "https://images.unsplash.com/photo-1578160112054-954a67602b88?w=200&h=200&fit=crop&auto=format", category: "主食", sales: 328 },
					{ id: 2, name: "红烧肉盖饭", desc: "软烂入味，五花肉配米饭，经典搭配", price: 15, img: "https://images.unsplash.com/photo-1603133872878-684f208fb84b?w=200&h=200&fit=crop&auto=format", category: "主食", sales: 256 },
					{ id: 3, name: "虾仁炒饭", desc: "新鲜虾仁，蛋炒饭打底，鲜香弹牙", price: 18, img: "https://images.unsplash.com/photo-1680674774705-90b4904b3a7f?w=200&h=200&fit=crop&auto=format", category: "主食", sales: 189 },
					{ id: 4, name: "牛肉拉面", desc: "手工拉面，汤底浓郁，牛肉片厚实", price: 16, img: "https://images.unsplash.com/flagged/photo-1556742524-750f2ab99913?w=200&h=200&fit=crop&auto=format", category: "面食", sales: 412 },
					{ id: 5, name: "番茄鸡蛋面", desc: "经典搭配，酸甜开胃，汤汁鲜美", price: 12, img: "https://images.unsplash.com/photo-1585032226651-759b368d7246?w=200&h=200&fit=crop&auto=format", category: "面食", sales: 298 },
					{ id: 7, name: "鲜肉小笼包", desc: "现蒸现卖，皮薄汁多，肉馅鲜美", price: 10, img: "https://images.unsplash.com/photo-1545809278-56c8739d74e1?w=200&h=200&fit=crop&auto=format", category: "点心", sales: 521 },
					{ id: 8, name: "猪肉水饺", desc: "手工现包，猪肉大葱馅，正宗口味", price: 11, img: "https://images.unsplash.com/photo-1518983546435-91f8b87fe561?w=200&h=200&fit=crop&auto=format", category: "点心", sales: 389 }
				],
				n2: [
					{ id: 11, name: "兰州拉面", desc: "正宗兰州风味，汤清肉嫩，面条劲道", price: 14, img: "https://images.unsplash.com/photo-1631709497146-a239ef373cf1?w=200&h=200&fit=crop&auto=format", category: "面食", sales: 501 },
					{ id: 12, name: "骨汤细面", desc: "熬制6小时骨汤，面条柔滑爽口", price: 13, img: "https://images.unsplash.com/photo-1600490036275-35f5f1656861?w=200&h=200&fit=crop&auto=format", category: "面食", sales: 275 },
					{ id: 13, name: "刀削面", desc: "现削现煮，口感筋道，浇头丰富", price: 14, img: "https://images.unsplash.com/photo-1627900440398-5db32dba8db1?w=200&h=200&fit=crop&auto=format", category: "面食", sales: 330 },
					{ id: 14, name: "扬州炒饭", desc: "精选东北大米，配料丰富香气四溢", price: 11, img: "https://images.unsplash.com/photo-1578160112054-954a67602b88?w=200&h=200&fit=crop&auto=format", category: "主食", sales: 180 },
					{ id: 15, name: "猪肉水饺", desc: "手工现包，猪肉大葱馅，正宗口味", price: 10, img: "https://images.unsplash.com/photo-1518983546435-91f8b87fe561?w=200&h=200&fit=crop&auto=format", category: "点心", sales: 290 },
					{ id: 16, name: "小笼包", desc: "现蒸现卖，皮薄汁多，肉馅鲜美", price: 9, img: "https://images.unsplash.com/photo-1545809278-56c8739d74e1?w=200&h=200&fit=crop&auto=format", category: "点心", sales: 445 }
				],
				s1: [
					{ id: 21, name: "红烧肉盖饭", desc: "软烂入味，五花肉配米饭，经典搭配", price: 14, img: "https://images.unsplash.com/photo-1603133872878-684f208fb84b?w=200&h=200&fit=crop&auto=format", category: "主食", sales: 390 },
					{ id: 22, name: "虾仁炒饭", desc: "新鲜虾仁，蛋炒饭打底，鲜香弹牙", price: 17, img: "https://images.unsplash.com/photo-1680674774705-90b4904b3a7f?w=200&h=200&fit=crop&auto=format", category: "主食", sales: 215 },
					{ id: 23, name: "宫保鸡丁饭", desc: "花生米搭配嫩滑鸡丁，微辣鲜香", price: 16, img: "https://images.unsplash.com/photo-1612755637313-9517f17d84b5?w=200&h=200&fit=crop&auto=format", category: "主食", sales: 460 },
					{ id: 24, name: "牛肉拉面", desc: "手工拉面，汤底浓郁，牛肉片厚实", price: 15, img: "https://images.unsplash.com/flagged/photo-1556742524-750f2ab99913?w=200&h=200&fit=crop&auto=format", category: "面食", sales: 380 },
					{ id: 25, name: "番茄鸡蛋面", desc: "经典搭配，酸甜开胃，汤汁鲜美", price: 11, img: "https://images.unsplash.com/photo-1585032226651-759b368d7246?w=200&h=200&fit=crop&auto=format", category: "面食", sales: 310 },
					{ id: 26, name: "鲜肉小笼包", desc: "现蒸现卖，皮薄汁多，肉馅鲜美", price: 10, img: "https://images.unsplash.com/photo-1545809278-56c8739d74e1?w=200&h=200&fit=crop&auto=format", category: "点心", sales: 498 },
					{ id: 27, name: "水饺", desc: "手工现包，猪肉大葱馅，正宗口味", price: 10, img: "https://images.unsplash.com/photo-1518983546435-91f8b87fe561?w=200&h=200&fit=crop&auto=format", category: "点心", sales: 340 }
				],
				s2: [
					{ id: 31, name: "扬州炒饭", desc: "精选东北大米，配料丰富香气四溢", price: 10, img: "https://images.unsplash.com/photo-1578160112054-954a67602b88?w=200&h=200&fit=crop&auto=format", category: "主食", sales: 280 },
					{ id: 32, name: "红烧肉盖饭", desc: "软烂入味，五花肉配米饭，经典搭配", price: 12, img: "https://images.unsplash.com/photo-1603133872878-684f208fb84b?w=200&h=200&fit=crop&auto=format", category: "主食", sales: 210 },
					{ id: 33, name: "骨汤细面", desc: "熬制6小时骨汤，面条柔滑爽口", price: 11, img: "https://images.unsplash.com/photo-1631709497146-a239ef373cf1?w=200&h=200&fit=crop&auto=format", category: "面食", sales: 195 },
					{ id: 34, name: "番茄鸡蛋面", desc: "经典搭配，酸甜开胃，汤汁鲜美", price: 10, img: "https://images.unsplash.com/photo-1585032226651-759b368d7246?w=200&h=200&fit=crop&auto=format", category: "面食", sales: 240 },
					{ id: 35, name: "猪肉水饺", desc: "手工现包，猪肉大葱馅，正宗口味", price: 9, img: "https://images.unsplash.com/photo-1518983546435-91f8b87fe561?w=200&h=200&fit=crop&auto=format", category: "点心", sales: 350 }
				]
			},
			categories: ["全部", "主食", "面食", "点心"],
			canteenId: "n1",
			canteenPickerOpen: false,
			mode: "dine-in",
			category: "全部",
			cart: [],
			cartOpen: false,
			searchText: ""
		};
	},
	computed: {
		currentCanteen() {
			return this.canteens.find(c => c.id === this.canteenId) || this.canteens[0];
		},
		menus() {
			return this.allMenus[this.canteenId] || [];
		},
		filteredMenus() {
			return this.menus.filter(m => {
				const matchCat = this.category === "全部" || m.category === this.category;
				const matchSearch = this.searchText === "" || m.name.includes(this.searchText) || m.desc.includes(this.searchText);
				return matchCat && matchSearch;
			});
		},
		totalQty() {
			return this.cart.reduce((s, i) => s + i.qty, 0);
		},
		totalPrice() {
			return this.cart.reduce((s, i) => s + i.qty * i.price, 0);
		}
	},
	methods: {
		selectCanteen(id) {
			if (id !== this.canteenId) {
				this.canteenId = id;
				this.cart = [];
				this.category = "全部";
				this.searchText = "";
			}
			this.canteenPickerOpen = false;
		},
		addToCart(item) {
			const idx = this.cart.findIndex(c => c.id === item.id);
			if (idx > -1) {
				this.cart[idx].qty += 1;
			} else {
				this.cart.push({ ...item, qty: 1 });
			}
		},
		removeFromCart(id) {
			const idx = this.cart.findIndex(c => c.id === id);
			if (idx === -1) return;
			if (this.cart[idx].qty === 1) {
				this.cart.splice(idx, 1);
			} else {
				this.cart[idx].qty -= 1;
			}
		},
		getQty(id) {
			const item = this.cart.find(c => c.id === id);
			return item ? item.qty : 0;
		},
		clearCart() {
			this.cart = [];
			this.cartOpen = false;
		}
	}
};
</script>

<style lang="scss" scoped>
.home-page { height: 100vh; display: flex; flex-direction: column; background: #f5f5f5; position: relative; overflow: hidden; }

.header { background: #fff; padding: 24rpx 32rpx 0; box-shadow: 0 2rpx 8rpx rgba(0,0,0,.04); }
.header-top { display: flex; align-items: flex-start; justify-content: space-between; margin-bottom: 24rpx; }
.canteen-selector { display: flex; flex-direction: column; }
.canteen-label { font-size: 22rpx; color: #999; }
.canteen-name-row { display: flex; align-items: center; gap: 8rpx; }
.canteen-name { font-size: 30rpx; font-weight: 500; color: #1a1a1a; }
.arrow-icon { font-size: 20rpx; color: #07C160; transition: transform .2s; }
.arrow-icon.rotated { transform: rotate(180deg); }
.header-actions { display: flex; align-items: center; gap: 16rpx; }
.canteen-tag { font-size: 20rpx; padding: 4rpx 16rpx; border-radius: 20rpx; font-weight: 500; }
.notify-btn { width: 64rpx; height: 64rpx; border-radius: 50%; background: #f0faf5; display: flex; align-items: center; justify-content: center; font-size: 28rpx; }

.mode-toggle { display: flex; background: #f5f5f5; border-radius: 40rpx; padding: 6rpx; margin-bottom: 24rpx; }
.mode-item { flex: 1; padding: 12rpx 0; border-radius: 40rpx; text-align: center; font-size: 28rpx; color: #666; transition: all .2s; }
.mode-item.active { background: #07C160; color: #fff; box-shadow: 0 2rpx 8rpx rgba(7,193,96,.3); }

.search-bar { display: flex; align-items: center; background: #f5f5f5; border-radius: 40rpx; padding: 16rpx 24rpx; margin-bottom: 24rpx; gap: 16rpx; }
.search-icon { font-size: 28rpx; }
.search-input { flex: 1; font-size: 28rpx; color: #333; background: transparent; }

.category-tabs { white-space: nowrap; padding-bottom: 20rpx; }
.tab-item { display: inline-block; font-size: 28rpx; color: #666; margin-right: 48rpx; padding-bottom: 8rpx; transition: all .2s; }
.tab-item.active { color: #07C160; font-weight: 500; border-bottom: 4rpx solid #07C160; }

.info-banner { padding: 16rpx 32rpx; display: flex; align-items: center; gap: 16rpx; font-size: 24rpx; }
.takeout-banner { background: #fff7e6; color: #fa8c16; }
.dinein-banner { background: #f0faf5; color: #07C160; }
.banner-text { font-size: 24rpx; }
.banner-item { display: flex; align-items: center; gap: 8rpx; }
.banner-divider { width: 2rpx; height: 24rpx; background: rgba(7,193,96,.3); }

.menu-list { flex: 1; padding: 20rpx 24rpx; }
.empty-state { display: flex; flex-direction: column; align-items: center; padding-top: 200rpx; }
.empty-icon { font-size: 72rpx; margin-bottom: 16rpx; }
.empty-text { font-size: 28rpx; color: #bbb; }

.menu-card { background: #fff; border-radius: 24rpx; padding: 24rpx; display: flex; gap: 24rpx; margin-bottom: 16rpx; box-shadow: 0 2rpx 8rpx rgba(0,0,0,.04); }
.menu-img { width: 160rpx; height: 160rpx; border-radius: 20rpx; flex-shrink: 0; background: #f5f5f5; }
.menu-info { flex: 1; min-width: 0; display: flex; flex-direction: column; }
.menu-name { font-size: 30rpx; font-weight: 500; color: #1a1a1a; overflow: hidden; text-overflow: ellipsis; white-space: nowrap; }
.menu-desc { font-size: 24rpx; color: #999; margin-top: 4rpx; overflow: hidden; text-overflow: ellipsis; display: -webkit-box; -webkit-line-clamp: 2; -webkit-box-orient: vertical; }
.menu-sales { font-size: 22rpx; color: #bbb; margin-top: 8rpx; }
.menu-bottom { display: flex; align-items: center; justify-content: space-between; margin-top: 12rpx; }
.menu-price { color: #07C160; font-weight: 500; }
.price-symbol { font-size: 24rpx; }
.price-value { font-size: 36rpx; }
.qty-control { display: flex; align-items: center; gap: 16rpx; }
.btn-minus { width: 48rpx; height: 48rpx; border-radius: 50%; border: 4rpx solid #07C160; display: flex; align-items: center; justify-content: center; color: #07C160; font-size: 32rpx; }
.btn-plus { width: 48rpx; height: 48rpx; border-radius: 50%; background: #07C160; display: flex; align-items: center; justify-content: center; color: #fff; font-size: 32rpx; }
.qty-num { font-size: 28rpx; font-weight: 500; color: #1a1a1a; min-width: 32rpx; text-align: center; }

.cart-bar { position: fixed; bottom: 0; left: 0; right: 0; padding: 0 24rpx 24rpx; padding-bottom: calc(24rpx + env(safe-area-inset-bottom)); z-index: 50; }
.cart-bar-inner { background: #1a1a1a; border-radius: 24rpx; display: flex; align-items: center; padding: 16rpx 24rpx; box-shadow: 0 8rpx 32rpx rgba(0,0,0,.2); }
.cart-icon-wrap { position: relative; width: 88rpx; height: 88rpx; background: #07C160; border-radius: 20rpx; display: flex; align-items: center; justify-content: center; margin-right: 24rpx; }
.cart-icon-text { font-size: 40rpx; }
.cart-badge { position: absolute; top: -10rpx; right: -10rpx; background: #f5222d; color: #fff; font-size: 20rpx; min-width: 36rpx; height: 36rpx; border-radius: 36rpx; display: flex; align-items: center; justify-content: center; padding: 0 8rpx; font-weight: 500; }
.cart-info { flex: 1; }
.cart-price { color: #fff; }
.cart-canteen { font-size: 22rpx; color: #666; }
.cart-checkout-btn { background: #07C160; color: #fff; padding: 16rpx 36rpx; border-radius: 20rpx; font-size: 28rpx; font-weight: 500; }

.overlay { position: fixed; inset: 0; background: rgba(0,0,0,.5); z-index: 100; }
.sheet { position: fixed; bottom: 0; left: 0; right: 0; background: #fff; border-radius: 48rpx 48rpx 0 0; z-index: 110; animation: slideUp .3s ease; }
@keyframes slideUp { from { transform: translateY(100%); } to { transform: translateY(0); } }
.sheet-handle { display: flex; justify-content: center; padding: 24rpx 0 8rpx; }
.handle-bar { width: 80rpx; height: 8rpx; background: #e0e0e0; border-radius: 8rpx; }
.sheet-body { padding: 0 32rpx 48rpx; }
.sheet-title { font-size: 32rpx; font-weight: 500; color: #1a1a1a; margin-bottom: 32rpx; display: block; }

.canteen-item { display: flex; align-items: center; gap: 24rpx; padding: 28rpx; border-radius: 24rpx; margin-bottom: 20rpx; background: #f8f8f8; transition: all .2s; }
.canteen-item.active { background: #f0faf5; border: 2rpx solid rgba(7,193,96,.3); }
.ci-icon { width: 88rpx; height: 88rpx; border-radius: 20rpx; display: flex; align-items: center; justify-content: center; font-size: 40rpx; flex-shrink: 0; }
.ci-info { flex: 1; }
.ci-name-row { display: flex; align-items: center; gap: 16rpx; margin-bottom: 8rpx; }
.ci-name { font-size: 30rpx; font-weight: 500; color: #1a1a1a; }
.ci-name.active { color: #07C160; }
.ci-tag { font-size: 20rpx; padding: 4rpx 12rpx; border-radius: 20rpx; }
.ci-details { display: flex; gap: 24rpx; font-size: 24rpx; color: #999; }
.check-icon { font-size: 36rpx; color: #07C160; flex-shrink: 0; }

.cart-sheet { max-height: 70vh; display: flex; flex-direction: column; }
.cart-sheet-header { display: flex; align-items: center; justify-content: space-between; padding: 32rpx 32rpx 24rpx; border-bottom: 2rpx solid #f0f0f0; }
.csh-left { display: flex; align-items: center; gap: 16rpx; }
.csh-title { font-size: 32rpx; font-weight: 500; color: #1a1a1a; }
.csh-canteen { font-size: 24rpx; color: #999; }
.csh-clear { font-size: 24rpx; color: #999; }

.cart-items-list { flex: 1; overflow-y: auto; padding: 16rpx 32rpx; max-height: 50vh; }
.cart-item-row { display: flex; align-items: center; gap: 24rpx; padding: 24rpx 0; border-bottom: 2rpx solid #f8f8f8; }
.cir-img { width: 96rpx; height: 96rpx; border-radius: 16rpx; }
.cir-info { flex: 1; }
.cir-name { font-size: 28rpx; font-weight: 500; color: #1a1a1a; display: block; }
.cir-price { font-size: 28rpx; color: #07C160; margin-top: 4rpx; }
.cir-qty { display: flex; align-items: center; gap: 16rpx; }
.bns, .bps { width: 40rpx; height: 40rpx; border-radius: 50%; display: flex; align-items: center; justify-content: center; }
.bns { border: 2rpx solid #07C160; color: #07C160; }
.bps { background: #07C160; color: #fff; }
.opsign { font-size: 28rpx; }
.qn { font-size: 28rpx; font-weight: 500; min-width: 32rpx; text-align: center; }

.cart-sheet-footer { padding: 32rpx; border-top: 2rpx solid #f0f0f0; }
.csf-total { display: flex; justify-content: space-between; align-items: center; margin-bottom: 24rpx; font-size: 28rpx; color: #666; }
.csf-price { font-size: 36rpx; font-weight: 500; color: #07C160; }
.csf-submit { width: 100%; background: #07C160; color: #fff; padding: 28rpx 0; border-radius: 20rpx; text-align: center; font-size: 32rpx; font-weight: 500; }
</style>
