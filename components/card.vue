<script setup>
defineProps({
	img: String,
	text: String,
})
</script>
<template>
	<button
		class="block-landing w-[100%] bg-[#0000000A] p-[30px] flex flex-col gap-[17px] hover:scale-[110%] hover:shadow-xl duration-300 ease-in-out"
	>
		<img :src="img" alt="" />
		<p class="text-[26px] text-start uppercase">{{ text }}</p>
	</button>
</template>
