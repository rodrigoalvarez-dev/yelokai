<script setup lang="ts">
import { computed, nextTick, onBeforeUnmount, onMounted, reactive, ref } from 'vue';
import AuthStory from './AuthStory.vue';

type Field = 'name' | 'email' | 'password' | 'password-confirmation';
const emptyFields = (): Record<Field, string> => ({ name: '', email: '', password: '', 'password-confirmation': '' });
const fields = reactive(emptyFields());
const errors = reactive(emptyFields());
const visible = reactive({ password: false, 'password-confirmation': false });
const registering = ref(window.location.hash === '#registro');
const form = ref<HTMLFormElement | null>(null);
const heading = ref<HTMLHeadingElement | null>(null);
const status = ref('');
const year = new Date().getFullYear();
const title = computed(() => registering.value ? 'Crear cuenta' : 'Iniciar sesión');

function updateTitle(): void {
    document.title = `${registering.value ? 'Crear cuenta' : 'Iniciar sesión'} · Yelokai`;
}

async function changeMode(): Promise<void> {
    registering.value = window.location.hash === '#registro';
    Object.assign(fields, emptyFields());
    Object.assign(errors, emptyFields());
    visible.password = false;
    visible['password-confirmation'] = false;
    status.value = '';
    updateTitle();
    await nextTick();
    heading.value?.focus();
}

function clearError(field: Field): void {
    errors[field] = '';
    status.value = '';
    if (field === 'password') errors['password-confirmation'] = '';
}

async function submit(): Promise<void> {
    status.value = '';
    Object.assign(errors, emptyFields());
    fields.email = fields.email.trim();
    await nextTick();
    const email = form.value?.querySelector<HTMLInputElement>('#email');
    if (registering.value && !fields.name.trim()) errors.name = 'Escribe tu nombre para continuar.';
    if (!fields.email || !email?.validity.valid) errors.email = 'Introduce un correo electrónico válido.';
    if (!fields.password) {
        errors.password = 'Introduce tu contraseña.';
    } else if (registering.value && fields.password.length < 8) {
        errors.password = 'La contraseña debe tener al menos 8 caracteres.';
    }
    if (registering.value && (!fields['password-confirmation'] || fields['password-confirmation'] !== fields.password)) {
        errors['password-confirmation'] = 'Las contraseñas deben coincidir.';
    }
    await nextTick();
    const invalid = form.value?.querySelector<HTMLInputElement>('[aria-invalid="true"]');
    if (invalid) {
        invalid.focus();
        return;
    }
    // Frontend preview: do not send or persist credentials.
    status.value = registering.value
        ? 'Formulario validado. La creación de cuentas estará disponible cuando se conecte el servicio de registro. No se ha creado ninguna cuenta.'
        : 'Formulario validado. El acceso estará disponible cuando se conecte el servicio de autenticación. No se ha iniciado sesión.';
}

onMounted(() => {
    updateTitle();
    window.addEventListener('hashchange', changeMode);
});
onBeforeUnmount(() => window.removeEventListener('hashchange', changeMode));
</script>

<template>
    <main class="auth-layout">
        <AuthStory />
        <section class="auth-panel" aria-label="Acceso a tu cuenta">
            <div class="form-container">
                <h2 id="form-title" ref="heading" tabindex="-1">{{ title }}</h2>
                <nav class="auth-tabs" aria-label="Opciones de acceso"><a :href="'#login'" id="login-tab" :aria-current="!registering ? 'page' : undefined">Iniciar sesión</a><a :href="'#registro'" id="register-tab" :aria-current="registering ? 'page' : undefined">Crear cuenta</a></nav>
                <form id="auth-form" ref="form" novalidate @submit.prevent="submit">
                    <div class="field" id="name-field" v-if="registering"><label for="name">Tu nombre</label><input id="name" v-model="fields['name']" :aria-invalid="errors['name'] ? true : undefined" @input="clearError('name')" type="text" autocomplete="name" placeholder="Nombre" maxlength="100" required aria-describedby="name-error"><p class="field-error" id="name-error">{{ errors['name'] }}</p></div>
                    <div class="field"><label for="email">Correo electrónico</label><input id="email" v-model="fields['email']" :aria-invalid="errors['email'] ? true : undefined" @input="clearError('email')" type="email" autocomplete="email" placeholder="tu@ejemplo.com" required aria-describedby="email-error"><p class="field-error" id="email-error">{{ errors['email'] }}</p></div>
                    <div class="field"><label for="password">Contraseña</label><div class="password-wrap"><input id="password" v-model="fields['password']" :aria-invalid="errors['password'] ? true : undefined" @input="clearError('password')" :type="visible['password'] ? 'text' : 'password'" :autocomplete="registering ? 'new-password' : 'current-password'" :placeholder="registering ? 'Crea una contraseña' : 'Tu contraseña'" required :aria-describedby="registering ? 'password-hint password-error' : 'password-error'"><button class="password-toggle" type="button" @click="visible['password'] = !visible['password']" :aria-label="`${visible['password'] ? 'Ocultar' : 'Mostrar'} contraseña`" :aria-pressed="visible['password']"><svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.6" aria-hidden="true"><path d="M2 12s3.5-7 10-7 10 7 10 7-3.5 7-10 7S2 12 2 12Z"/><circle cx="12" cy="12" r="3"/></svg></button></div><p class="field-hint" id="password-hint" v-if="registering">Usa al menos 8 caracteres.</p><p class="field-error" id="password-error">{{ errors['password'] }}</p></div>
                    <div class="field" id="confirmation-field" v-if="registering"><label for="password-confirmation">Confirma tu contraseña</label><div class="password-wrap"><input id="password-confirmation" v-model="fields['password-confirmation']" :aria-invalid="errors['password-confirmation'] ? true : undefined" @input="clearError('password-confirmation')" :type="visible['password-confirmation'] ? 'text' : 'password'" autocomplete="new-password" placeholder="Repite la contraseña" required aria-describedby="password-confirmation-error"><button class="password-toggle" type="button" @click="visible['password-confirmation'] = !visible['password-confirmation']" :aria-label="`${visible['password-confirmation'] ? 'Ocultar' : 'Mostrar'} confirmación de contraseña`" :aria-pressed="visible['password-confirmation']"><svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.6" aria-hidden="true"><path d="M2 12s3.5-7 10-7 10 7 10 7-3.5 7-10 7S2 12 2 12Z"/><circle cx="12" cy="12" r="3"/></svg></button></div><p class="field-error" id="password-confirmation-error">{{ errors['password-confirmation'] }}</p></div>
                    <button class="submit-button" type="submit"><span id="submit-label">{{ registering ? 'Crear cuenta' : 'Entrar' }}</span><span aria-hidden="true">→</span></button>
                    <p class="form-status" id="form-status" role="status" :hidden="!status">{{ status }}</p>
                </form>

            </div>
            <footer class="panel-footer"><span>© {{ year }} Yelokai</span></footer>
        </section>
    </main>
</template>
