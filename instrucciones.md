# Guía de SOPS y age

Esta guía explica cómo instalar SOPS y age en Windows, crear las claves y la configuración de SOPS, y trabajar con ficheros cifrados tanto en Git como fuera de un repositorio.

## 1. Qué hace cada herramienta

- **age** genera pares de claves y cifra o descifra ficheros.
- **SOPS** permite editar ficheros estructurados (como YAML y JSON) cifrando sus valores y usando age para proteger la clave de cifrado.
- La **clave pública** `age1...` se puede compartir y se configura en `.sops.yaml`.
- La **clave privada** (línea `AGE-SECRET-KEY-...`) permite descifrar. Debe mantenerse privada y no se debe subir a Git ni enviar junto al fichero cifrado.

## 2. Instalar en Windows

Abre PowerShell.

### Instalar age

Con `winget`:

```powershell
winget install --id FiloSottile.age -e
```

### Instalar SOPS

Con `winget`:

```powershell
winget install --id SecretsOPerationS.SOPS -e
```

Si `winget` no encuentra el paquete, descarga el ejecutable de Windows desde [las releases oficiales de SOPS](https://github.com/getsops/sops/releases). Guarda `sops-vX.Y.Z.amd64.exe` en una carpeta incluida en `PATH` y cámbiale el nombre a `sops.exe`.

Cierra y vuelve a abrir PowerShell si acabas de instalar las herramientas. Comprueba que están disponibles:

```powershell
age --version
age-keygen --version
sops --version
```

## 3. Crear una clave age

En Windows, SOPS busca por defecto la clave privada en `%AppData%\sops\age\keys.txt`. Comprueba primero si existe la carpeta y si ya tienes una clave:

```powershell
$ageKey = "$env:APPDATA\sops\age\keys.txt"
Test-Path "$env:APPDATA\sops\age"   # carpeta
Test-Path $ageKey                    # clave
```

Si la carpeta no existe (`False`), créala (si ya existe, el comando no hace nada):

```powershell
New-Item -ItemType Directory -Force "$env:APPDATA\sops\age"
```

Si la clave devuelve `False`, créala:

```powershell
age-keygen -o $ageKey
```

Si devuelve `True`, **no la sobrescribas**: podría ser necesaria para descifrar ficheros que ya existen.

Obtén la clave pública para usarla en `.sops.yaml`:

```powershell
age-keygen -y $ageKey
```

La salida empieza por `age1`. Es la clave pública; se puede compartir con quien necesite cifrar ficheros para ti. La clave privada permanece en `keys.txt`: protégela, guárdala en una copia segura y no la añadas al repositorio.

Si guardas la clave privada en otra ubicación, indícasela a SOPS en la sesión actual de PowerShell:

```powershell
$env:SOPS_AGE_KEY_FILE = "C:\ruta\segura\keys.txt"
```

## 4. Crear y entender `.sops.yaml`

`.sops.yaml` es la configuración del repositorio o carpeta: indica qué claves públicas se usan para cifrar cada fichero. Se puede guardar en Git porque contiene claves públicas, no privadas.

En la raíz del proyecto, crea `.sops.yaml` con una regla como esta y sustituye el destinatario de ejemplo por la clave pública obtenida en el paso anterior:

```yaml
creation_rules:
  - path_regex: config\.yaml$
    age: age1REEMPLAZAR_POR_LA_CLAVE_PUBLICA
```

El patrón `path_regex` determina a qué ficheros se aplica la regla. Por ejemplo, `.*\.ya?ml$` abarcaría todos los ficheros YAML. Si hay reglas para varios ficheros, define una regla por destinatario o grupo de destinatarios y comprueba que los patrones coincidan con los nombres reales.

En esta carpeta ya existe `.sops.yaml` y contiene una regla para `config.yaml`. Por tanto, consérvala y verifica que el destinatario configurado corresponde a una clave pública cuya clave privada esté disponible para las personas que deban descifrar el fichero.

## 5. Cifrar, editar y descifrar

Ejecuta estos comandos desde la carpeta que contiene `.sops.yaml`, o indica la configuración con `--config`.

### Cifrar un YAML en texto claro

El fichero debe coincidir con una regla de `.sops.yaml`. Para el ejemplo `config.yaml`:

```powershell
sops --encrypt --in-place config.yaml
```

Hazlo solo si el fichero está actualmente en texto claro. Al terminar, sus valores deben aparecer cifrados y el documento incluirá metadatos `sops`.

### Crear o editar el fichero cifrado de forma segura

```powershell
sops config.yaml
```

SOPS abre el editor configurado en el sistema y cifra los cambios al guardar y cerrar. Si el fichero ya está cifrado, lo descifra temporalmente para editarlo y vuelve a cifrarlo al finalizar.

### Consultar el contenido descifrado

```powershell
sops --decrypt config.yaml
```

El texto descifrado se imprime en la terminal; evita ejecutarlo en pantallas o registros compartidos. Si necesitas generar una copia temporal:

```powershell
sops --decrypt config.yaml > config.decrypted.yaml
```

No subas esa copia a Git, elimínala cuando termines y evita dejarla en carpetas sincronizadas o compartidas.

### Usar una configuración distinta

Para un fichero que está fuera del árbol donde SOPS encuentra `.sops.yaml`, indica la ruta de configuración:

```powershell
sops --config "C:\ruta\al\proyecto\.sops.yaml" "C:\ruta\al\fichero\config.yaml"
```

Si el fichero coincide con una regla de esa configuración, se aplican sus destinatarios.

## 6. Flujo de trabajo con Git

1. Guarda `.sops.yaml` y los ficheros cifrados en el repositorio.
2. No guardes en el repositorio `keys.txt`, ficheros descifrados ni copias temporales. Si hace falta, añade sus nombres al `.gitignore`.
3. Antes de preparar el commit, confirma que el fichero sigue cifrado:

   ```powershell
   sops --decrypt config.yaml
   git status --short
   ```

4. Añade solo los ficheros de configuración pública y cifrados:

   ```powershell
   git add .sops.yaml config.yaml
   git diff --cached
   git commit -m "Actualiza configuración cifrada"
   ```

Git puede mostrar diferencias en el texto cifrado y los metadatos; no uses una versión descifrada para resolver conflictos ni la pegues en comentarios o tickets. Para resolver cambios, edita el fichero cifrado con `sops config.yaml` y vuelve a comprobarlo.

### Compartir el acceso con otra persona

1. La otra persona genera su propio par de claves age y te comparte **solo su clave pública**.
2. Añade esa clave pública a la regla `age` de `.sops.yaml` (se pueden especificar varios destinatarios separados por comas).
3. Actualiza los destinatarios del fichero existente:

   ```powershell
   sops updatekeys config.yaml
   ```

4. Comparte `.sops.yaml` y el fichero cifrado por Git. Cada persona descifra usando su propia clave privada.

No envíes la clave privada por Git, correo, chat o junto al fichero cifrado. Si se pierde, SOPS no puede recuperar por sí solo el contenido anterior: debe haber otro destinatario autorizado que aún pueda descifrarlo.

## 7. Usar SOPS fuera de Git

SOPS funciona con ficheros locales aunque no estén en un repositorio. Usa `.sops.yaml` como en los ejemplos anteriores o pasa su ruta con `--config`. Después puedes transferir el fichero cifrado mediante el canal que corresponda; comparte la clave privada por un mecanismo seguro y separado, o cifra para la clave pública de cada destinatario.

Si otra persona necesita descifrar un fichero, debe tener:

- el fichero cifrado;
- una versión de `.sops.yaml` si necesita crear o actualizar ficheros;
- su clave privada age correspondiente a uno de los destinatarios del fichero.

## 8. Referencias oficiales

- [SOPS: documentación y releases](https://github.com/getsops/sops)
- [age: documentación e instalación](https://github.com/FiloSottile/age)
- [Documentación de SOPS sobre age](https://getsops.io/docs/)
