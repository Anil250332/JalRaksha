<script lang="ts">
  import { registerSchema, type User } from '@jalrakshak/contracts';
  import { api } from '../lib/api/client';
  import { errorMessage } from '../lib/format';
  import Icon from '../lib/components/Icon.svelte';
  import LoginForm from '../features/auth/LoginForm.svelte';
  export let onlogin: (user: User) => void;
  export let registrationAllowed = true;
  let register = false; let name = ''; let email = ''; let password = ''; let error = ''; let message = ''; let busy = false;
  async function submit() {
    const parsed = registerSchema.safeParse({ name, email, password });
    if (!parsed.success) { error = parsed.error.issues[0]!.message; return; }
    busy = true; error = '';
    try { await api.register(parsed.data); register = false; message = 'Account created. Sign in to continue.'; } catch (e) { error = errorMessage(e); } finally { busy = false; }
  }
</script>
<main class="auth-layout">
  <section class="auth-intro"><a class="brand" href="#/login"><span class="brand-mark"><Icon name="drop" size={23} /></span>JalRakshak</a><div class="auth-heading"><span class="eyebrow">COMMUNITY WATER MANAGEMENT</span><h1>Know the schedule.<br />Track the progress.</h1><p>Water supply, resident reports and repair updates in one place.</p><div class="auth-features"><span><Icon name="calendar" />Area-wise schedules</span><span><Icon name="report" />Issue reporting</span><span><Icon name="tool" />Repair tracking</span></div></div><p class="auth-footnote">Resident reports and verified lab results are kept separate.</p></section>
  <section class="auth-main"><div class="auth-card"><span class="eyebrow">{register ? 'RESIDENT ACCOUNT' : 'WELCOME BACK'}</span><h2>{register ? 'Create your account' : 'Sign in to JalRakshak'}</h2><p class="muted mb-7">{register ? 'Report issues and follow repairs in your area.' : 'Access your community dashboard.'}</p>
    {#if message}<div class="success-box mb-4" role="status">{message}</div>{/if}
    {#if register}<form class="form-stack" on:submit|preventDefault={submit}>
      {#if error}<div class="error-box" role="alert">{error}</div>{/if}
      <label>Full name<input bind:value={name} autocomplete="name" required minlength="2" maxlength="100" /></label>
      <label>Email address<input type="email" bind:value={email} autocomplete="email" required maxlength="254" /></label>
      <label>Password<input type="password" bind:value={password} autocomplete="new-password" required minlength="10" maxlength="128" /><span class="helper">At least 10 characters.</span></label>
      <button class="button primary full" disabled={busy}>{busy ? 'Creating account…' : 'Create resident account'}</button>
    </form>{:else}<LoginForm ondone={onlogin} />{/if}
    {#if registrationAllowed || register}<p class="auth-switch">{register ? 'Already have an account?' : 'New to your community dashboard?'} <button class="text-button" on:click={() => { register = !register; error = ''; message = ''; }}>{register ? 'Sign in' : 'Register'}</button></p>{/if}
  </div></section>
</main>
