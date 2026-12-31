# Plugin GeelyHub para Jeedom

**GeelyHub** integra tus vehículos Geely conectados (EV, PHEV / EM-i o ICE) en **Jeedom Core 4.4+**, ofreciendo telemetría en tiempo real, widget automotriz moderno y controles remotos seguros.

Incluye **dos modos de funcionamiento** en un único plugin:
1. **Modo Hub (`hub`, recomendado):** Se conecta a tu servidor central **Geely Hub** (Raspberry Pi / Docker, puerto por defecto `8085`) para compartir la sesión con toda la familia, Home Assistant y Atajos de iOS sin expulsar a la app oficial.
2. **Modo Directo (`direct`):** Se conecta directamente a Geely Cloud desde el daemon Python de Jeedom (`geelyhubd`), sin necesidad de servidor externo.

---

## Características principales

- **Telemetría en tiempo real:** Nivel de batería (`soc`), autonomía eléctrica (`range`), autonomía de combustible y total (`fuel_range`, `total_range`), estado de carga (`charging_status`), puertas/maletero/capó/techo solar/ventanillas, presiones TPMS (4 ruedas), batería 12V, temperaturas interior/exterior, coordenadas GPS (`location`), odómetro (`odometer`) y última sincronización (`last_update`).
- **Control remoto:** Bloquear/desbloquear puertas (con confirmación y PIN opcional), climatización (`climate_on` / `climate_off`, temperatura objetivo, descongelación, G-Clean, asientos), maletero, techo solar, carga programada, buscar vehículo y refresco bajo demanda (`refresh`).
- **Soporte de modelos europeos y globales:** Detección automática de `EX5 / E5` (`E245`), `Starray EM-i` (`P145` / `G636`), `EX2` (`E22H`) y `Monjaro` (`KX11`).

---

## Instalación y configuración

1. Instala **GeelyHub** desde Jeedom Market (o mediante archivo ZIP).
2. Abre **Plugins → Objetos conectados → GeelyHub** y pulsa **Instalar dependencias**.
3. En **Configuración del plugin**:
   - Elige el **Modo de conexión**:
     - **`Hub`**: indica la URL de tu Geely Hub (ej. `http://192.168.0.102:8085`) y tu **API Key** (`ghub_...`).
     - **`Direct`**: introduce tu email de Geely, región (`EU`, `GLOBAL`, `APAC`), código país ISO-2 (`ES`) y sigue el asistente CAPTCHA + OTP por correo.
   - Configura el **Intervalo de sondeo** (recomendado `5` minutos) y el **Puerto socket local** (`55100`).
   - *(Opcional)* Configura un **PIN de seguridad** (4–8 dígitos) para proteger la apertura de puertas.
4. Guarda y arranca el **Daemon (`geelyhubd`)**.
5. Pulsa **Sincronizar vehículos** para crear los equipos automáticamente.

---

## Buenas prácticas y protección de batería 12V

- Mantén el **Intervalo de sondeo** en `5` minutos o más para no despertar continuamente la TCU del coche y proteger la batería auxiliar de 12V.
- No ejecutes simultáneamente `geely-hub` y el modo `Direct` con la misma cuenta Geely, ya que Geely Cloud solo permite una sesión activa por cuenta.

---

## Descargo y limitación de responsabilidad

- **Sin afiliación oficial:** GeelyHub es un proyecto independiente sin afiliación ni respaldo de Geely Auto ni Zhejiang Geely Holding Group.
- **Garantía «tal cual» (AGPL):** El software se ofrece sin garantías; el usuario asume toda responsabilidad por comandos remotos, bloqueos de cuenta o consumo de batería 12V.
- **Seguridad vital:** Nunca dejes niños ni mascotas dentro del vehículo confiando en alertas automáticas dependientes de APIs en la nube.
