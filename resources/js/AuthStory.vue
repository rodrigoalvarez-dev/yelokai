<template>
        <section class="story" aria-label="Bienvenido a Yelokai">
            <a class="brand" :href="'#login'" aria-label="Yelokai, inicio"><img class="brand-logo" :src="'/yelokai.svg'" alt="Yelokai" width="174" height="40"></a>
            <div class="story-content">
                <h1>Tus cuentas,<br><em>en orden.</em></h1>
                <div class="illustration" aria-hidden="true">
                    <div class="orbit orbit-one"></div><div class="orbit orbit-two"></div>
                    <div class="balance-card"><div class="card-top"><span>MI BALANCE</span><span aria-hidden="true">↗</span></div><small>Saldo disponible</small><strong>2.450<span>,00 €</span></strong><div class="chart"><i></i><i></i><i></i><i></i><i></i><i></i><i></i><i></i><i></i><i></i><i></i><i></i></div></div>
                    <div class="shared-card"><span class="shared-icon">↔</span><div><strong>Gastos compartidos</strong></div><span class="check">✓</span></div>
                </div>
            </div>
        </section>
</template>
