<script lang="ts">
  import type { User } from '@jalrakshak/contracts';
  import { api, setToken } from '../../lib/api/client';
  import { errorMessage } from '../../lib/format';
  export let ondone: (user: User) => void;
  let email = ''; let password = ''; let busy = false; let error = '';
  const demo = import.meta.env.VITE_DEMO_MODE === 'true';
  async function submit() {
    if (busy) return;
    busy = true; error = '';
    try { const result = await api.login(email, password); setToken(result.token); ondone(result.user); }
    catch (e) { error = errorMessage(e); } finally { busy = false; }
  }
</script>
<form on:submit|preventDefault={submit} class="form-stack">
  {#if error}<div class="error-box" role="alert">{error}</div>{/if}
  <label>Email address<input type="email" bind:value={email} autocomplete="username" required placeholder="you@example.com" maxlength="254" /></label>
  <label>Password<input type="password" bind:value={password} autocomplete="current-password" required maxlength="128" /></label>
  <button class="button primary full" disabled={busy}>{busy ? 'Signing in…' : 'Sign in'}</button>
  <p class="helper">Use the account provided by your community administrator.</p>
  {#if demo}
    <div class="demo-box"><strong>Local demo accounts</strong><p>Fictional data for testing.</p><div class="flex flex-wrap gap-2 mt-3">{#each ['resident', 'operator', 'admin'] as role}<button type="button" class="button small secondary capitalize" on:click={() => { email = `${role}@jalrakshak.demo`; password = 'JalDemo@2026'; }}>{role}</button>{/each}</div></div>
  {/if}
</form>
