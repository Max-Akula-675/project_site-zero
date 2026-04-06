<script setup>
const scrollToSection = id => {
	setTimeout(() => {
		const element = document.getElementById(id)
		if (element) {
			element.scrollIntoView({ behavior: 'smooth', block: 'start' })
		}
	}, 100)
}
</script>

<template>
	<div>
		<div class="header py-[20px] flex items-center justify-between">
			<div class="container_header max-w-[1350px] flex items-center gap-[30px]">
				<div class="logo">
					<img src="/logo.svg" alt="logo" />
				</div>
				<nav class="navigation flex gap-[25px]">
					<a href="#" @click="scrollToSection('landing')">Landing</a>
					<a href="#" @click="scrollToSection('company')">Company</a>
					<a href="#" @click="scrollToSection('cms')">CMS Pages</a>
					<a href="#" @click="scrollToSection('utility')">Utility</a>
				</nav>
			</div>
			<div class="container-cart_search flex items-center gap-[20px]">
				<button
					class="px-[26px] py-[15px] bg-black text-white hover:bg-[#ffc918] duration-500 ease-in-out"
				>
					$ 129 Buy Now
				</button>
				<button>
					<img src="/search.svg" alt="search" />
				</button>
				<button>
					<img src="/cart.svg" alt="cart" />
				</button>
			</div>
		</div>
		<slot />
		<div class="line h-[1px] w-[100%] bg-[#f1f1f1] mt-[100px] mb-[60px]"></div>
		<div class="footer pb-[100px]">
			<div
				class="container_footer max-w-[1350px] w-[100%] flex justify-between max-lg:grid max-lg:gap-[40px]"
			>
				<div class="input-archors">
					<div class="title_footer text-2xl">
						<h1>Subscribe our newsletter</h1>

						<div class="input h-[40px] flex items-center mb-[200px]">
							<input
								class="min-w-[370px] h-[100%] border border-[#e2e1df] px-[15px] text-lg"
								type="seacrh"
							/>
							<button
								class="w-[120px] h-[100%] bg-black text-white hover:bg-[#ffc918] duration-500 ease-in-out"
							>
								Send
							</button>
						</div>
					</div>
					<nav class="archors flex">
						<a href="#"><img src="/Be.svg" alt="Be" /></a>
						<a href="#"><img src="/Basketball.svg" alt="Basketball" /></a>
						<a href="#"><img src="/v.svg" alt="V" /></a>
					</nav>
				</div>
				<div class="navigation-block flex gap-[16px]">
					<div class="grid gap-[30px]">
						<div class="landing w-[200px]">
							<div class="title h-[30px] mb-[13px] text-2xl">Landing Pages</div>
							<div class="grid gap-[13px] text-base">
								<a href="#">Landing 1</a>
								<a href="#">Landing 2</a>
								<a href="#">Landing 3</a>
								<a href="#">Landing 4</a>
							</div>
						</div>
						<div class="company w-[200px]">
							<div class="title h-[30px] mb-[13px] text-2xl">Company</div>
							<div class="grid gap-[13px] text-base">
								<a href="#">About 1</a>
								<a href="#">About 2</a>
								<a href="#">Contact 1</a>
								<a href="#">Contact 2</a>
								<a href="#">Contact 3</a>
								<a href="#">Team</a>
								<a href="#">FAQ</a>
							</div>
						</div>
					</div>
					<div class="cms_utility flex gap-[16px]">
						<div class="cms w-[200px]">
							<div class="title h-[30px] mb-[13px] text-2xl">CMS Pages</div>
							<div class="grid gap-[13px] text-base">
								<a href="#">Blog 1</a>
								<a href="#">Blog 2</a>
								<a href="#">Blog 3</a>
								<a href="#">Single Post Page</a>
								<a href="#">Shop 1</a>
								<a href="#">Shop 2</a>
								<a href="#">Single Product Page</a>
								<a href="#">Careers</a>
								<a href="#">Single Careers Page</a>
								<a href="#">Works</a>
								<a href="#">Single Work Page</a>
							</div>
						</div>
						<div class="utility w-[200px]">
							<div class="title h-[30px] mb-[13px] text-2xl">Utility</div>
							<div class="grid gap-[13px] text-base">
								<a href="#">Coming Soon</a>
								<a href="#">Password</a>
								<a href="#">Privacy Policy</a>
								<a href="#">Terms And Conditions</a>
								<a href="#">404</a>
								<a href="#">Licensing</a>
								<a href="#">Style Guide</a>
							</div>
						</div>
					</div>
				</div>
			</div>
		</div>
	</div>
</template>

<style scoped>
a {
	position: relative;
	width: max-content;
}
a::after {
	content: '';
	width: 0;
	position: absolute;
	bottom: -2px;
	left: 0;
	height: 2px;
	background-color: black;
	transition: 0.3s;
}

a:hover::after {
	width: 100%;
}
a:active::after {
	background-color: #e2b013;
}

a:active {
	color: #e2b013;
}

.archors a::after {
	border: none;
}
</style>
