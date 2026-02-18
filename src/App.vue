<script setup lang="ts">
import Button from './components/button.vue';

function showAlert(message: string) {
	alert(message);
}
</script>

<template>
	<div class="flex items-center justify-center h-screen">
		<Button class="px-6 py-3" @click="showAlert('Button clicked!')">
			Click Me
		</Button>
	</div>
</template>

<style scoped></style>
