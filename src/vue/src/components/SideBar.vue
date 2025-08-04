<script>
export default {
	name: "SideBar"
}
</script>

<template>
<div class="sidebar">
	<div class="title">
		<h1>Prompt Scheduler</h1>
	</div>
</div>
</template>

<style scoped>
.sidebar {
	width: 15vw;
	height: 100vh;
	background: var(--darker-blue);
	border-top-right-radius: 20px;
	border-bottom-right-radius: 20px;
	box-shadow:
		4px 0 24px 4px rgba(30, 30, 60, 0.25),   /* strong horizontal shadow */
		0 8px 32px 0 rgba(0, 0, 0, 0.14);

	.title {
		display: flex;
		justify-content: center;
		align-items: center;
		color: white;
		padding: 30px 0;
	}
}
</style>