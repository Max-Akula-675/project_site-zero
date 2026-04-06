<script setup>
const iconsItems = [
	{ urlImg: '/corona.svg', text: 'Smooth Interactions' },
	{ urlImg: '/infinity.svg', text: 'Many Page layouts' },
	{ urlImg: '/square.svg', text: 'Fully Responsive' },
	{ urlImg: '/watch.svg', text: 'Fast Customization' },
]

const landingItems = [
	{ img: '/landing1.png', text: 'Landing 1' },
	{ img: '/landing2.png', text: 'Landing 2' },
	{ img: '/landing3.png', text: 'Landing 3' },
	{ img: '/landing4.png', text: 'Landing 4' },
]

const companyItems = [
	{ img: '/company1.png', text: 'About 1' },
	{ img: '/company2.png', text: 'About 2' },
	{ img: '/company3.png', text: 'Contact 1' },
	{ img: '/company4.png', text: 'Contact 2' },
	{ img: '/company5.png', text: 'Contact 3' },
	{ img: '/company6.png', text: 'Team' },
	{ img: '/company7.png', text: 'Faq' },
]

const cmsItems = [
	{ img: '/cms1.png', text: 'works' },
	{ img: '/cms2.png', text: 'Blog 1' },
	{ img: '/cms3.png', text: 'blog 2' },
	{ img: '/cms4.png', text: 'blog 3' },
	{ img: '/cms5.png', text: 'shop 1' },
	{ img: '/cms6.png', text: 'shop 2' },
	{ img: '/cms7.png', text: 'careers' },
	{ img: '/cms8.png', text: 'single product page' },
	{ img: '/cms9.png', text: 'Single post page' },
	{ img: '/cms10.png', text: 'Single careers page' },
	{ img: '/cms11.png', text: 'single work page' },
]

const utilItems = [
	{ img: '/util1.png', text: 'Coming soon' },
	{ img: '/util2.png', text: '404' },
	{ img: '/util3.png', text: 'Password' },
	{ img: '/util4.png', text: 'privacy policy' },
	{ img: '/util5.png', text: 'Terms and condition' },
]
</script>

<template>
	<div class="main-container">
		<div class="container max-w-[1350px] m-0">
			<div class="general_page flex justify-between">
				<div class="flex flex-col justify-center">
					<div
						class="label-general_page max-w-[130px] bg-[#E2B013] flex items-center justify-center text-sm text-white uppercase mb-[40px]"
					>
						<p>Desing Addicted</p>
					</div>
					<div class="title-general_page max-w-[660px]">
						<h1 class="text-8xl">A stylish UI Kit</h1>
						<h2 class="text-[50px]">for all web creatives</h2>
						<p class="text-[26px]">
							Zero is a Webflow Ecommerce and CMS UI kit including several
							carefully designed page layouts.
						</p>
					</div>
					<div class="icons w-max-[522px] flex justify-between mt-[87px]">
						<div
							v-for="icon in iconsItems"
							key="icon"
							class="icon w-[81px] flex flex-col gap-[15px] justify-center"
						>
							<img :src="icon.urlImg" alt="" />
							<p class="icon_text text-center">{{ icon.text }}</p>
						</div>
					</div>
				</div>
				<img
					class="max-w-[100%] h-auto object-cover"
					src="/generalImg.png"
					alt="image"
				/>
			</div>
		</div>
		<!-- <div
			class="Zero_Desing max-w-[1350px] py-[100px] flex justify-between items-center gap-[50px]"
		>
			<img class="max-w-[660px]" src="/page2.png" alt="" />
			<div class="flex flex-col justify-center">
				<div class="title-page2 max-w-[660px]">
					<h1 class="text-8xl">Zero Design</h1>
					<p class="text-[26px]">
						Includes a total of 10 static pages, divided like this: 4 Landing
						pages, 2 About pages, 2 Contact page, 1 Team page, 1 FAQ page. In
						addition to these, there are Webflow CMS driven pages: Blog (in 2
						variations), Shop (in 2 variations), Works and Careers. All with
						their respective single pages!
					</p>
					<div class="buttons grid gap-[8px] mt-[28px]">
						<div class="flex gap-[10px]">
							<button
								class="w-[max-content] py-[9px] pl-[16px] pr-[30px] bg-black text-white hover:bg-[#ffc918] duration-500 ease-in-out"
							>
								4 LANDING
							</button>
							<button
								class="w-[max-content] py-[9px] pl-[16px] pr-[30px] bg-black text-white hover:bg-[#ffc918] duration-500 ease-in-out"
							>
								2 ABOUT
							</button>
							<button
								class="w-[max-content] py-[9px] pl-[16px] pr-[30px] bg-black text-white hover:bg-[#ffc918] duration-500 ease-in-out"
							>
								3 CONTACT
							</button>
						</div>
						<div class="flex gap-[10px]">
							<button
								class="w-[max-content] py-[9px] pl-[16px] pr-[30px] bg-black text-white hover:bg-[#ffc918] duration-500 ease-in-out"
							>
								3 BLOG
							</button>
							<button
								class="w-[max-content] py-[9px] pl-[16px] pr-[30px] bg-black text-white hover:bg-[#ffc918] duration-500 ease-in-out"
							>
								2 SHOP
							</button>
						</div>
						<div class="flex gap-[10px]">
							<button
								class="w-[max-content] py-[9px] pl-[16px] pr-[30px] bg-black text-white hover:bg-[#ffc918] duration-500 ease-in-out"
							>
								WORKS
							</button>
							<button
								class="w-[max-content] py-[9px] pl-[16px] pr-[30px] bg-black text-white hover:bg-[#ffc918] duration-500 ease-in-out"
							>
								TEAM
							</button>
							<button
								class="w-[max-content] py-[9px] pl-[16px] pr-[30px] bg-black text-white hover:bg-[#ffc918] duration-500 ease-in-out"
							>
								CAREERS
							</button>
						</div>
						<div class="flex gap-[10px]">
							<button
								class="w-[max-content] py-[9px] pl-[16px] pr-[30px] bg-black text-white hover:bg-[#ffc918] duration-500 ease-in-out"
							>
								FORMS
							</button>
							<button
								class="w-[max-content] py-[9px] pl-[16px] pr-[30px] bg-black text-white hover:bg-[#ffc918] duration-500 ease-in-out"
							>
								UTILITY
							</button>
						</div>
					</div>
				</div>
			</div>
		</div>
		<div
			id="landing"
			class="landing_pages max-w-[1350px] py-[100px] flex flex-col justify-center gap-[60px]"
		>
			<div
				class="title-pages w-[max-content] pl-[30px] pr-[100px] pt-[6px] pb-[14px] uppercase text-4xl text-white bg-black"
			>
				<p>Landing Pages</p>
			</div>
			<div class="grid grid-cols-2 gap-y-[78px] gap-x-[46px]">
				<Card
					v-for="item in landingItems"
					key="item"
					:img="item.img"
					:text="item.text"
				/>
			</div>
		</div>
		<div
			id="company"
			class="company_pages max-w-[1350px] py-[100px] flex flex-col justify-center gap-[60px]"
		>
			<div
				class="title-pages w-[max-content] pl-[30px] pr-[100px] pt-[6px] pb-[14px] text-4xl text-white bg-black"
			>
				<p>Company</p>
			</div>
			<div class="grid grid-cols-3 gap-y-[78px] gap-x-[46px]">
				<Card
					v-for="item in companyItems"
					key="item"
					:img="item.img"
					:text="item.text"
				/>
			</div>
		</div>

		<div
			id="cms"
			class="cms_page max-w-[1350px] py-[100px] flex flex-col justify-center gap-[60px]"
		>
			<div
				class="title-pages w-[max-content] pl-[30px] pr-[100px] pt-[6px] pb-[14px] text-4xl text-white bg-black"
			>
				<p>CMS Pages</p>
			</div>
			<div class="grid grid-cols-2 gap-y-[78px] gap-x-[46px]">
				<Card
					v-for="item in cmsItems"
					key="item"
					:img="item.img"
					:text="item.text"
				/>
			</div>
		</div>

		<div
			id="utility"
			class="utility_page max-w-[1350px] py-[100px] flex flex-col justify-center gap-[60px]"
		>
			<div
				class="title-pages w-[max-content] pl-[30px] pr-[100px] pt-[6px] pb-[14px] text-4xl text-white bg-black"
			>
				<p>Utility</p>
			</div>
			<div class="grid grid-cols-2 gap-y-[78px] gap-x-[46px]">
				<Card
					v-for="item in utilItems"
					key="item"
					:img="item.img"
					:text="item.text"
				/>
			</div>
		</div> -->
	</div>
</template>
