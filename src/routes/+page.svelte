<script lang="ts">
	let title = '';
	let todos: { id: number; text: string; done: boolean }[] = [];

	function addTodo() {
		if (!title.trim()) return;

		todos = [...todos, { id: Date.now(), text: title.trim(), done: false }];
		title = '';
	}

	function toggleDone(id: number) {
		todos = todos.map((todo) => (todo.id === id ? { ...todo, done: !todo.done } : todo));
	}

	function removeTodo(id: number) {
		todos = todos.filter((todo) => todo.id !== id);
	}
</script>

<svelte:head>
	<title>To Do List with SvelteKit</title>
	<meta name="description" content="Svelte demo app" />
</svelte:head>

<main class="mx-auto max-w-md p-4">
	<h1 class="my-8 text-center text-3xl font-bold">To Do List with SvelteKit</h1>

	<form on:submit|preventDefault={addTodo} class="flex gap-2">
		<input
			type="text"
			bind:value={title}
			placeholder="Masukkan judul ..."
			required
			class="flex-1 rounded border px-2 py-1"
		/>
		<button type="submit" class="rounded bg-blue-500 px-3 py-1 text-white hover:bg-blue-600">
			Add
		</button>
	</form>

	<ul class="mt-6 space-y-2">
		{#each todos as todo (todo.id)}
			<li class="flex items-center justify-between rounded border px-2 py-1">
				<label class="flex items-center gap-2">
					<input type="checkbox" checked={todo.done} on:change={() => toggleDone(todo.id)} />
					<span class:line-through={todo.done}>{todo.text}</span>
				</label>
				<button on:click={() => removeTodo(todo.id)} class="text-red-500 hover:text-red-700">
					✕
				</button>
			</li>
		{/each}
	</ul>
</main>

<style>
	.line-through {
		text-decoration: line-through;
		color: gray;
	}
</style>
