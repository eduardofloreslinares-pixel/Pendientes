# Pendientes

Una lista local para iPhone (iOS 26 o posterior). Escribe un pendiente y toca su círculo para marcarlo o deshacer. Desliza hacia la izquierda y toca Borrar para eliminar un ítem; mantenlo presionado y elige Editar para cambiar su texto. Los ítems hechos permanecen visibles 60 minutos y después se ven en Archivo, donde pueden restaurarse. El widget de inicio muestra únicamente la lista (hasta 6 ítems en pequeño y mediano, y 10 en grande) y permite marcar sin abrir la app. iOS puede retrasar el refresco del widget al vencer la hora.

El código está en Pendientes-iOS.zip. Descomprímelo y ejecuta `xcodegen generate` para abrir el proyecto en Xcode. GitHub Actions verifica el modelo y produce Pendientes.ipa sin firma.

## Firma para iPhone
El IPA no se instala directamente. Firma la app y su extensión PendientesWidget.appex con el mismo equipo, sus perfiles respectivos y el mismo App Group `group.com.eduardo.pendientes`, o usa un App Group propio y cámbialo tanto en project.yml como en Shared/Store.swift antes de compilar. Si el método de sideload no conserva la extensión y el App Group compartido, el widget no funcionará aunque la app pueda abrirse.

### SideStore
Usa **Pendientes-SideStore.ipa**: contiene una firma ad hoc sin certificado ni perfil, para que SideStore lea el App Group antes de aplicar tu firma. Conserva la extensión. Instala encima con el mismo identificador y abre Pendientes una vez para migrar los ítems que se hayan guardado localmente. **Pendientes.ipa** sigue disponible sin ninguna firma.

El widget usa un fondo de material translúcido en el modo normal. El efecto Liquid Glass nativo sobre el fondo de pantalla depende de que iOS aplique la apariencia **Transparente/Clear** a la pantalla de inicio.
