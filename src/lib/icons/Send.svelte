<script>
	/**
	 * Upward send mark - site comment/contact composers (`send="arrow"`).
	 * Team chat keeps the Alpha logo via ChatComposer `send="brand"`.
	 * @type {{ size?: number, className?: string }}
	 */
	let { size = 14, className = '' } = $props();
</script>

<span class="icon {className}" style:width="{(size / 16)}rem" style:height="{(size / 16)}rem">
	<svg viewBox="0 0 16 16" width={size} height={size} fill="none" aria-hidden="true">
		<path
			d="M0.093017 14.7565C-0.246417 15.4354 0.399308 16.188 1.12218 15.956L6.19826 14.3228C6.29805 14.2907 6.38708 14.2318 6.45561 14.1524C6.52415 14.0731 6.56955 13.9765 6.58683 13.8731L7.71771 7.09068C7.77085 6.77239 8.228 6.77239 8.28115 7.09068L9.41145 13.8725C9.42864 13.976 9.474 14.0728 9.54254 14.1522C9.61108 14.2316 9.70016 14.2906 9.80003 14.3228L14.8778 15.956C15.6007 16.1885 16.2464 15.436 15.907 14.7565L8.76687 0.474007C8.45086 -0.158002 7.54971 -0.158002 7.23313 0.474007L0.093017 14.7565Z"
			fill="currentColor"
			fill-opacity="0.92"
		/>
	</svg>
</span>

<style>
	.icon {
		display: inline-flex;
		align-items: center;
		justify-content: center;
		flex-shrink: 0;
		line-height: 0;
		color: inherit;
	}

	.icon :global(svg) {
		display: block;
		width: 100%;
		height: 100%;
	}
</style>