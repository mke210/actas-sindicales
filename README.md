# Actas Sindicales · Delegación D-2-104

App web de un solo archivo (`index.html`) para grabar las reuniones sindicales y generar el **acta de acuerdos en Word**.

- 🎙 Iniciar, pausar/reanudar (micrófono activado/desactivado) y terminar la grabación.
- 📝 Transcripción en vivo con el dictado de Google Chrome (gratis, sin claves).
- 📌 Registro de acuerdos durante la reunión, con el punto del orden del día y quién tiene la palabra.
- ☁ Audios, transcripciones y actas guardados en Firebase.
- 📄 Word con encabezado de la delegación, orden del día, desarrollo, acuerdos (PRIMERO, SEGUNDO…), firmas, lista de asistencia y la transcripción como anexo.
- 💬 Chat para preguntar sobre las actas («¿qué se acordó sobre el convivio?»), con Gemini o, sin clave, con búsqueda por palabras.

Sin configurar Firebase, la app funciona en **modo local** (todo queda en el navegador), útil para probarla.

---

## 1. Crear el proyecto de Firebase

1. Entra a <https://console.firebase.google.com> y crea un proyecto (por ejemplo `actas-d2104`).
2. **Authentication → Comenzar → Correo electrónico/contraseña → Habilitar.**
   En la pestaña *Usuarios*, crea una cuenta para cada integrante de la comisión que usará la app.
3. **Realtime Database → Crear base de datos** (modo bloqueado).
4. **Storage → Comenzar.** Storage pide activar el plan **Blaze** (pago por uso). Incluye una cuota gratuita amplia; para unas cuantas reuniones al mes normalmente no se paga nada. Configura una alerta de presupuesto en Google Cloud por seguridad.
5. **Configuración del proyecto → Tus apps → Web (</>)**, registra la app y copia el objeto `firebaseConfig`.
6. Abre `index.html`, busca `FIREBASE_CONFIG` (al inicio del segundo `<script>`) y pega ahí tus datos.

## 2. Reglas de seguridad (importante)

Con correo y contraseña habilitados, cualquiera podría crear una cuenta. Por eso solo podrán entrar los correos que tú autorices.

### Realtime Database → Reglas

```json
{
  "rules": {
    "reuniones": {
      ".read": "auth != null && root.child('permitidos').child(auth.token.email.replace('.', ',')).val() === true",
      ".write": "auth != null && root.child('permitidos').child(auth.token.email.replace('.', ',')).val() === true"
    },
    "transcripciones": {
      ".read": "auth != null && root.child('permitidos').child(auth.token.email.replace('.', ',')).val() === true",
      ".write": "auth != null && root.child('permitidos').child(auth.token.email.replace('.', ',')).val() === true"
    },
    "config": {
      ".read": "auth != null && root.child('permitidos').child(auth.token.email.replace('.', ',')).val() === true",
      ".write": "auth != null && root.child('permitidos').child(auth.token.email.replace('.', ',')).val() === true"
    }
  }
}
```

Luego, en la pestaña **Datos** de Realtime Database, agrega a mano el nodo `permitidos` con cada correo **en minúsculas** y los puntos cambiados por comas:

```
permitidos
 ├─ secretario,general@gmail,com : true
 └─ profe,chan@gmail,com        : true
```

### Storage → Reglas

Escribe los mismos correos en la lista:

```
rules_version = '2';
service firebase.storage {
  match /b/{bucket}/o {
    function esMiembro() {
      return request.auth != null
        && request.auth.token.email in ['secretario.general@gmail.com', 'profe.chan@gmail.com'];
    }
    match /reuniones/{rid}/{archivo} {
      allow read, delete: if esMiembro();
      allow create, update: if esMiembro()
        && request.resource.size < 300 * 1024 * 1024
        && request.resource.contentType.matches('audio/.*');
    }
  }
}
```

## 3. Publicar en GitHub Pages

1. Crea un repositorio y sube `index.html` y `README.md`.
2. **Settings → Pages → Branch: `main` / root → Save.**
3. Abre la dirección `https://TU-USUARIO.github.io/NOMBRE-DEL-REPO/`.
4. En Firebase, **Authentication → Configuración → Dominios autorizados**, agrega `TU-USUARIO.github.io`.

GitHub Pages usa HTTPS, que es obligatorio para que el navegador permita el micrófono.

## Cómo se usa

1. **＋ Nueva reunión** → revisa tipo, fecha, lugar, sede, orden del día y asistentes.
2. **Grabar** → *Iniciar grabación*. Con el mismo botón pausas (el micrófono se desactiva) y reanudas.
   - Cambia el **punto del orden del día** conforme avanza la asamblea (*Siguiente ▸*).
   - Indica **quién tiene la palabra** si quieres que aparezca en la transcripción.
   - **📌 Registrar acuerdo** cuando se apruebe algo, o toca 📌 en cualquier fragmento.
   - **✍️ Escribir nota** si el dictado falla o quieres agregar algo a mano.
3. **⏹ Terminar** → el audio se guarda primero en el dispositivo y después se sube a Firebase. Si falla la subida, queda guardado y aparece el botón *☁ Subir* para reintentar. Puedes grabar varias partes en la misma reunión.
4. **Acta** → hora de clausura, desarrollo de cada punto (con *Insertar lo dicho en este punto*), acuerdos y firmantes.
5. **📄 Descargar acta en Word.**

## Orden del día y convocatoria

En la pestaña **📋 Datos** de cada reunión:

- Agrega puntos escribiéndolos o tocando un **punto frecuente**; muévelos con ▲▼ o quítalos con ✕. «Asuntos generales» y «Clausura» se mantienen al final.
- Llena quién convoca, su cargo, la fecha de emisión y los avisos finales.
- **📄 Descargar orden del día en Word** genera la convocatoria de una hoja: encabezado, lugar y fecha, texto de convocatoria con día, hora y sede, los puntos numerados, «Atentamente», el lema y la firma.

El lema y el orden predeterminado se cambian en ⚙️ Ajustes. Puedes crear la reunión días antes, enviar la convocatoria y el día de la asamblea grabar en esa misma reunión.

## Chat: preguntar a las actas

Botón **💬 Preguntar** en la lista de reuniones (o 💬 dentro de una reunión para preguntar solo sobre ella).

- **Con clave de Gemini:** responde preguntas completas citando la fecha de la reunión y el número de acuerdo. Crea la clave gratis en <https://aistudio.google.com/apikey> y pégala en ⚙️ Ajustes → *Asistente de preguntas*. La clave se guarda en Firebase (nodo `config`, protegido por las reglas), así que la configuras una sola vez para todos.
- **Sin clave:** busca las palabras de tu pregunta en acuerdos, desarrollo y transcripciones.
- Para responder, el contenido de las actas se envía a Google. En el nivel gratuito, Google puede usar esos datos para mejorar sus productos; si eso les preocupa, activen la facturación en AI Studio o desmarquen «Incluir transcripciones».
- Si Google retira el modelo configurado, la app busca sola otro modelo *Flash* disponible.

En **⚙️ Ajustes** se cambian el encabezado del acta, el nombre de la delegación, el lugar y la sede, los firmantes y el orden del día predeterminados.

## Limitaciones del dictado del navegador

- Funciona bien en **Chrome de escritorio**. Necesita internet; el audio, no.
- En **Android**, Chrome puede sonar un “bip” cada vez que el dictado se reinicia, y en algunos equipos no permite grabar y dictar a la vez. Si eso pasa, la app avisa y **el audio se sigue grabando**.
- No distingue voces: por eso existe el selector “Quién tiene la palabra”.
- No transcribe audios ya grabados, solo lo que se escucha en vivo.
- El audio del dictado lo procesa Google.
- Mantén la pantalla encendida y la app abierta mientras grabas (la app pide que la pantalla no se apague).

Avisen en la asamblea que la reunión se graba para levantar el acta.

---

powered by elprofe chan
