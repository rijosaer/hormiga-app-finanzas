<img src="portada.png" alt="Hormiga — app de finanzas personales" width="100%">

# Hormiga · App de finanzas personales

App Android · Septiembre a noviembre de 2026 · En uso por usuarios reales

Hormiga ayuda a llevar las cuentas de la casa sin esfuerzo: registras un gasto con una foto del recibo o diciéndolo en voz alta, y la app te avisa de los «gastos hormiga», esos gastos pequeños que se repiten y se comen el sueldo.

> El código es privado. Este repositorio es la vitrina del proyecto.

## Qué construí

- **Registro con IA:** foto del recibo o dictado por voz; la IA llena el gasto y tú solo confirmas.
- **Gasto hormiga:** regla configurable por monto y por frecuencia.
- **Funciona sin internet:** guarda todo en el teléfono y sincroniza cuando vuelve la señal.
- **Cuentas seguras:** cada usuario solo ve sus datos, con entrada con Google o código y desbloqueo con huella.
- **Bolsillos, deudas y grupo familiar** para compartir gastos de la casa.
- **Diseño para teléfono y tablet**, con una mascota propia.

## Cómo lo construí

Lo desarrollé con **Claude Code** como agente de programación. Diseñé la app en Figma, definí el orden de trabajo (base de datos, cuentas, registro, IA) y revisé y probé cada parte en emulador y en teléfonos reales. La base de datos tiene pruebas automáticas.

**Tecnologías:** React Native · Expo · TypeScript · Supabase (PostgreSQL, funciones, almacenamiento) · SQLite · Gemini
