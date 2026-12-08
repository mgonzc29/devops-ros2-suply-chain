# devops-ros2-suply-chain

## Estructura del repositorio

```text
devops-ros2-suply-chain/
├── .github/
│   └── workflows/
│       └── provenance.yml
├── claves/
│   ├── cosign.key
│   └── cosign.pub
├── resultados/
│   ├── tmp/
│   │   ├── image.tsv
│   │   ├── sbom-modified.json
│   │   ├── source-sbom-v2.json
│   │   ├── source-sbom.json
│   │   ├── source-v2.tsv
│   │   └── source.tsv
│   ├── diff-source-image.txt
│   ├── diff-update.txt
│   ├── grype-report.json
│   ├── sbom.bundle.json
│   ├── sbom.json
│   └── trivy-report.json
├── .gitignore
├── AI_USAGE.md
├── README.md
├── requirements.txt
└── robot_node.py
```

## Extracción del digest de la imagen

Se extrae el identificador criptográfico único (digest SHA-256) de la imagen de Docker de ROS 2 y se guarda en la variable `IMAGE`. Esto garantiza que los siguientes análisis apunten exactamente a esa versión inmutable del contenedor, evitando que futuras actualizaciones bajo la misma etiqueta alteren los resultados.

```bash
miguel-gc@miguel-gc-IdeaPad-Gaming-3-15ACH6:~/MasterCiber/devSecOps/reposPract/pract2SupplyChain$ IMAGE=$(docker image inspect ros:jazzy-ros-base --format '{{index .RepoDigests 0}}') 
echo "$IMAGE"
ros@sha256:c7f97b40c5f31c00622bad14535a1fda6cc4d650f3c4c1b21e898cb68e68f75c
```

## Análisis de vulnerabilidades con Trivy

Utilizamos Trivy para auditar la seguridad de la imagen mediante análisis estático (SCA). El comando escanea tanto los paquetes del sistema operativo (ubuntu 24.04) como las dependencias de código (python-pkg) en busca de vulnerabilidades conocidas (CVE) y secretos expuestos. En este caso se muestra el comando que exporta dicha salida en formato JSON (`resultados/trivy-report.json`).

```bash
miguel-gc@miguel-gc-IdeaPad-Gaming-3-15ACH6:~/MasterCiber/devSecOps/reposPract/pract2SupplyChain$ trivy image --format json --output resultados/trivy-report.json "$IMAGE"
2026-12-02T12:23:31+01:00	INFO	[vuln] Vulnerability scanning is enabled
2026-12-02T12:23:31+01:00	INFO	[secret] Secret scanning is enabled
2026-12-02T12:23:31+01:00	INFO	[secret] If your scanning is slow, please try '--scanners vuln' to disable secret scanning
2026-12-02T12:23:31+01:00	INFO	[secret] Please see https://trivy.dev/docs/v0.71/guide/scanner/secret#recommendation for faster secret detection
2026-12-02T12:23:31+01:00	INFO	Detected OS	family="ubuntu" version="24.04"
2026-12-02T12:23:31+01:00	INFO	[ubuntu] Detecting vulnerabilities...	os_version="24.04" pkg_num=463
2026-12-02T12:23:31+01:00	INFO	Number of language-specific files	num=1
2026-12-02T12:23:31+01:00	INFO	[python-pkg] Detecting vulnerabilities...
```

## Generación del SBOM y análisis con Grype

Se genera el SBOM (Software Bill of Materials) de la imagen con Syft, que inventaría todos los paquetes y componentes del contenedor (paquetes del SO, dependencias de lenguaje, ficheros, licencias, etc.) y lo exporta en formato CycloneDX JSON (estándar de OWASP) al fichero `resultados/sbom.json`. A continuación se ejecuta Grype sobre ese SBOM para detectar vulnerabilidades conocidas (CVE) en los paquetes inventariados: primero contra `sbom:resultados/sbom.json` para ver el resumen por consola y después exportando el informe completo en formato JSON (`resultados/grype-report.json`). El escaneo analiza la distro ubuntu 24.04 (paquetes deb) y las dependencias Python.

```bash
miguel-gc@miguel-gc-IdeaPad-Gaming-3-15ACH6:~/MasterCiber/devSecOps/reposPract/pract2SupplyChain$ syft "$IMAGE" -o cyclonedx-json > resultados/sbom.json
grype sbom:resultados/sbom.json
grype sbom:resultados/sbom.json -o json > resultados/grype-report.json
 ✔ Loaded image                    ros@sha256:c7f97b40c5f31c00622bad14535a1fda6cc4d650f3c  
 ✔ Parsed image                    sha256:59c0d0d0d99cd63ca9d50dded5f496e011f682ad7c65d0d  
 ✔ Cataloged contents              02db8fb063199840e9e24b915bc5d23cf06d01ea1fb8b893ca11b8  
   ├── ✔ Packages                        [759 packages]  
   ├── ✔ Executables                     [1,547 executables]  
   ├── ✔ File metadata                   [32,016 locations]  
   └── ✔ File digests                    [32,016 files]  
 ✔ Vulnerability DB                [updated]  
 ✔ Scanned for vulnerabilities     [713 vulnerability matches]  
   ├── by severity: 30 critical, 393 high, 1619 medium, 806 low, 25 negligible
   └── by status:   74 fixed, 2799 not-fixed, 2160 ignored 
...
...
```

## Comparación de componentes entre la carpeta de trabajo y la imagen

A continuación, se compara lo que hay en nuestra carpeta de trabajo con lo que hay dentro de la imagen de Docker de ROS 2 para ver qué diferencias existen. Primero, se usa Syft para crear una lista de los componentes de nuestra carpeta (`resultados/tmp/source-sbom.json`) y, con `jq`, se saca solo el nombre y la versión de cada cosa a un archivo de texto (`resultados/tmp/source.tsv`). Se hace lo mismo con la imagen de Docker (`resultados/tmp/image.tsv`) y, por último, el comando `diff` compara los dos archivos y guarda las diferencias en `resultados/diff-source-image.txt`:

```bash
miguel-gc@miguel-gc-IdeaPad-Gaming-3-15ACH6:~/MasterCiber/devSecOps/reposPract/pract2SupplyChain$ syft dir:. -o cyclonedx-json > resultados/tmp/source-sbom.json
jq -r '.components[]? | [.name, .version] | @tsv' resultados/tmp/source-sbom.json | sort -u > resultados/tmp/source.tsv
jq -r '.components[]? | [.name, .version] | @tsv' resultados/sbom.json | sort -u > resultados/tmp/image.tsv
diff -u resultados/tmp/source.tsv resultados/tmp/image.tsv > resultados/diff-source-image.txt
```

Como indica la práctica, este paso debe hacerse sobre la carpeta de nuestra aplicación y su imagen ya construida, porque la imagen base vacía no representa una aplicación real. Después, se cambia la versión de la librería PyYAML en el archivo `requirements.txt` (pasando de la versión [6.0.1] a la 6.0.2), se vuelve a generar la lista de componentes de la carpeta (`resultados/tmp/source-v2.tsv`) y se compara con la anterior (`resultados/diff-update.txt`):

```bash
miguel-gc@miguel-gc-IdeaPad-Gaming-3-15ACH6:~/MasterCiber/devSecOps/reposPract/pract2SupplyChain$ echo "PyYAML==6.0.2" > requirements.txt
syft dir:. -o cyclonedx-json > resultados/tmp/source-sbom-v2.json
jq -r '.components[]? | [.name, .version] | @tsv' resultados/tmp/source-sbom-v2.json | sort -u > resultados/tmp/source-v2.tsv
diff -u resultados/tmp/source.tsv resultados/tmp/source-v2.tsv > resultados/diff-update.txt
```

## Firma y verificación del inventario SBOM

Ahora pasamos a firmar el inventario SBOM, lo que permite validarlo y comprobar su autenticidad. Esto es fundamental, ya que es el archivo sobre el que se toman decisiones de seguridad antes del despliegue.

```bash
miguel-gc@miguel-gc-IdeaPad-Gaming-3-15ACH6:~/MasterCiber/devSecOps/reposPract/pract2SupplyChain$ cosign generate-key-pair --output-key-prefix claves/cosign
cosign sign-blob --key claves/cosign.key --bundle resultados/sbom.bundle.json resultados/sbom.json
cosign verify-blob --key claves/cosign.pub --bundle resultados/sbom.bundle.json resultados/sbom.json
Enter password for private key: 
Enter password for private key again: 
Private key written to claves/cosign.key
Public key written to claves/cosign.pub

	The sigstore service, hosted by sigstore a Series of LF Projects, LLC, is provided pursuant to the Hosted Project Tools Terms of Use, available at https://lfprojects.org/policies/hosted-project-tools-terms-of-use/.
	Note that if your submission includes personal data associated with this signed artifact, it will be part of an immutable record.
	This may include the email address associated with the account with which you authenticate your contractual Agreement.
	This information will be used for signing this artifact and will be stored in public transparency logs and cannot be removed later, and is subject to the Immutable Record notice at https://lfprojects.org/policies/hosted-project-tools-immutable-records/.

By typing 'y', you attest that (1) you are not submitting the personal data of any other person; and (2) you understand and agree to the statement and the Agreement terms at the URLs listed above.
Are you sure you would like to continue? [y/N] y
Enter password for private key: 
Using payload from: resultados/sbom.json
tlog entry created with index: 4299631778
Wrote bundle to file resultados/sbom.bundle.json
MEQCIGJfs93ruGySA1SQobKluownbst97tXWA7OqTlOh76NJAiB6+Cyt4gUT5lFzSKNxCI0Y3xzvTVVBqI4Pix4ArFiPzw==
Verified OK
miguel-gc@miguel-gc-IdeaPad-Gaming-3-15ACH6:~/MasterCiber/devSecOps/reposPract/pract2SupplyChain$ 
```

Ahora creamos una copia y alteramos su contenido. Una vez hecho esto comprobamos con la clave pública la validez y autenticidad del mismo, obteniendo efectivamente un error ya que ha sido modificado.

```bash
miguel-gc@miguel-gc-IdeaPad-Gaming-3-15ACH6:~/MasterCiber/devSecOps/reposPract/pract2SupplyChain$ cp resultados/sbom.json resultados/tmp/sbom-modified.json
echo 'Modified content' >> resultados/tmp/sbom-modified.json
cosign verify-blob --key claves/cosign.pub --bundle resultados/sbom.bundle.json resultados/tmp/sbom-modified.json
Error: error verifying bundle: matching bundle to payload: bundle="ed4c1167004ff372876d6534c77ba74afd23cc946098a705d37e03f825d0c3cc", payload="9ba4365343dc1af6193e3c71db6fbcff046a149427ca2c2eaa03d89dca1e71e0"
error during command execution: error verifying bundle: matching bundle to payload: bundle="ed4c1167004ff372876d6534c77ba74afd23cc946098a705d37e03f825d0c3cc", payload="9ba4365343dc1af6193e3c71db6fbcff046a149427ca2c2eaa03d89dca1e71e0"
miguel-gc@miguel-gc-IdeaPad-Gaming-3-15ACH6:~/MasterCiber/devSecOps/reposPract/pract2SupplyChain$
```

## Procedencia de construcción (build provenance)

Una firma demuestra que un archivo no ha sido alterado, pero no explica cómo ni dónde se creó. Para cubrir esto se utiliza la procedencia de construcción (build provenance), un certificado firmado (attestation) que vincula el archivo generado con el código exacto (commit) y el flujo automático (workflow) que lo produjo. Para probarlo en la práctica, se ha creado un archivo Python de ejemplo (`robot_node.py`) que simula un nodo básico de ROS 2. Después, se ha configurado un flujo de trabajo manual en GitHub Actions (`.github/workflows/provenance.yml`) con los permisos necesarios para leer el repositorio y emitir certificados de procedencia. Al ejecutarse, descarga el código, empaqueta `robot_node.py` en el archivo `robot-demo.tar.gz`, genera su certificado de origen y sube el resultado para poder verificarlo después.

### Verificación práctica de la procedencia

Para comprobar la autenticidad y el origen del artefacto generado en la cadena de suministro, se realiza el proceso de verificación en local mediante la interfaz de línea de comandos de GitHub (`gh`). Para ello, se ejecuta una serie de comandos que consultan la API de GitHub para obtener el identificador del artefacto generado en la ejecución del workflow, descarga el paquete comprimido en formato ZIP, extrae de su interior el archivo `robot-demo.tar.gz`, elimina el ZIP temporal y lanza la verificación criptográfica contra el repositorio y el flujo de trabajo firmante:

```bash
ARTIFACT_ID=$(gh api repos/mgonzc29/devops-ros2-suply-chain/actions/runs/48105630050/artifacts --jq '.artifacts[0].id') &&

gh api repos/mgonzc29/devops-ros2-suply-chain/actions/artifacts/$ARTIFACT_ID/zip > robot-demo.zip &&

unzip -o robot-demo.zip &&

rm robot-demo.zip &&

gh attestation verify robot-demo.tar.gz

--repo mgonzc29/devops-ros2-suply-chain

--signer-workflow mgonzc29/devops-ros2-suply-chain/.github/workflows/provenance.yml
```

Si todo el proceso es correcto, la terminal confirma que la verificación ha tenido éxito, cómo se ve a continuación, validando que el archivo `robot-demo.tar.gz` no ha sufrido alteraciones y que fue construido legítimamente por el workflow `provenance.yml` dentro del repositorio especificado.

```bash
miguel-gc@miguel-gc-IdeaPad-Gaming-3-15ACH6:~/MasterCiber/devSecOps/reposPract/pract2SupplyChain$ gh attestation verify robot-demo.tar.gz \
  --repo mgonzc29/devops-ros2-suply-chain \
  --signer-workflow mgonzc29/devops-ros2-suply-chain/.github/workflows/provenance.yml
Loaded digest sha256:c0262f1c7b7b1e2593f8f5a54cd7b1d7745f3b945486ac731ade8fd7a357e636 for file://robot-demo.tar.gz
Loaded 1 attestation from GitHub API

The following policy criteria will be enforced:
- Predicate type must match:................ https://slsa.dev/provenance/v1
- Source Repository Owner URI must match:... https://github.com/mgonzc29
- Source Repository URI must match:......... https://github.com/mgonzc29/devops-ros2-suply-chain
- Subject Alternative Name must match regex: ^https://github\.com/mgonzc29/devops-ros2-suply-chain/\.github/workflows/provenance\.yml(@(refs/.*|[0-9a-fA-F]+))?$
- OIDC Issuer must match:................... https://token.actions.githubusercontent.com

✓ Verification succeeded!

The following 1 attestation matched the policy criteria

- Attestation #1
  - Build repo:..... mgonzc29/devops-ros2-suply-chain
  - Build workflow:. .github/workflows/provenance.yml@refs/heads/main
  - Signer repo:.... mgonzc29/devops-ros2-suply-chain
  - Signer workflow: .github/workflows/provenance.yml@refs/heads/main

miguel-gc@miguel-gc-IdeaPad-Gaming-3-15ACH6:~/MasterCiber/devSecOps/reposPract/pract2SupplyChain$ 
```

## Automatización de una puerta de seguridad (Vulnerability Gate)

Para bloquear el despliegue de una imagen con vulnerabilidades graves, se puede definir un control automático mediante Syft y Trivy. Aquí se ilustran los comandos directos en consola: se genera el inventario SBOM (`resultados/sbom.json`), se guarda el informe de Trivy (`resultados/trivy-report.json`) y se ejecuta una comprobación final filtrando por severidad `HIGH` y `CRITICAL` con `--exit-code 1`, devolviendo un código de error que detiene las fases posteriores si detecta algún fallo de ese nivel. Este mismo control puede integrarse en un workflow de CI/CD (como GitHub Actions), configurando la subida de evidencias con `if: always()` para conservar los informes aunque el análisis bloquee el flujo. Además, este bloqueo estricto es solo un ejemplo ilustrativo y no un umbral universal, ya que en producción debe evaluarse la alcanzabilidad real de cada vulnerabilidad.

```bash
miguel-gc@miguel-gc-IdeaPad-Gaming-3-15ACH6:~/MasterCiber/devSecOps/reposPract/pract2SupplyChain$ IMAGE=$(docker image inspect ros:jazzy-ros-base --format '{{index .RepoDigests 0}}')

syft "$IMAGE" -o cyclonedx-json > resultados/sbom.json
trivy image --format json --output resultados/trivy-report.json "$IMAGE"
trivy image --severity HIGH,CRITICAL --exit-code 1 "$IMAGE"
echo "Código de salida: $?"
 ✔ Loaded image                                                                                                                                          ros@sha256:c7f97b40c5f31c00622bad14535a1fda6cc4d650f3c4c1b21e898cb68e68f75c
 ✔ Parsed image                                                                                                                                              sha256:59c0d0d0d99cd63ca9d50dded5f496e011f682ad7c65d0d0f9192b1e1ef4b8b2
 ✔ Cataloged contents                                                                                                                                               02db8fb063199840e9e24b915bc5d23cf06d01ea1fb8b893ca11b84c30861d3a
   ├── ✔ Packages                        [759 packages]  
   ├── ✔ Executables                     [1,547 executables]  
   ├── ✔ File metadata                   [32,016 locations]  
   └── ✔ File digests                    [32,016 files]  
2026-12-08T17:36:52+01:00       INFO    [vulndb] Need to update DB
2026-12-08T17:36:52+01:00	INFO	[vulndb] Downloading vulnerability DB...
2026-12-08T17:36:52+01:00	INFO	[vulndb] Downloading artifact...	repo="mirror.gcr.io/aquasec/trivy-db:2"
145.46 MiB / 145.46 MiB [---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------] 100.00% 27.84 MiB p/s 5.4s
2026-12-08T17:36:58+01:00	INFO	[vulndb] Artifact successfully downloaded	repo="mirror.gcr.io/aquasec/trivy-db:2"
...
...
...

│                │                 │          │          │                   │               │ ucount resource limit...                                     │
│                │                 │          │          │                   │               │ https://avd.aquasec.com/nvd/cve-2026-99950                   │
│                ├─────────────────┤          │          │                   ├───────────────┼──────────────────────────────────────────────────────────────┤
│                │ CVE-2026-99957  │          │          │                   │               │ kernel: kernel: Denial of Service via out-of-bounds write in │
│                │                 │          │          │                   │               │ the IOSM driver...                                           │
│                │                 │          │          │                   │               │ https://avd.aquasec.com/nvd/cve-2026-99957                   │
│                ├─────────────────┤          │          │                   ├───────────────┼──────────────────────────────────────────────────────────────┤
│                │ CVE-2026-99979  │          │          │                   │               │ kernel: kernel: Denial of Service via use-after-free in IPv6 │
│                │                 │          │          │                   │               │ address management                                           │
│                │                 │          │          │                   │               │ https://avd.aquasec.com/nvd/cve-2026-99979                   │
│                ├─────────────────┤          │          │                   ├───────────────┼──────────────────────────────────────────────────────────────┤
│                │ CVE-2026-99990  │          │          │                   │               │ kernel: kernel: Denial of service via use-after-free in ALSA │
│                │                 │          │          │                   │               │ emux driver                                                  │
│                │                 │          │          │                   │               │ https://avd.aquasec.com/nvd/cve-2026-99990                   │
└────────────────┴─────────────────┴──────────┴──────────┴───────────────────┴───────────────┴──────────────────────────────────────────────────────────────┘

📣 Notices:
  - Version 0.77.0 of Trivy is now available, current version is 0.71.2

To suppress version checks, run Trivy scans with the --skip-version-check flag

Código de salida: 1
miguel-gc@miguel-gc-IdeaPad-Gaming-3-15ACH6:~/MasterCiber/devSecOps/reposPract/pract2SupplyChain$
```

## Criterio de autorización para producción

Para autorizar el paso a producción, se aplica una política basada en las evidencias obtenidas durante todo el flujo: cualquier fallo de integridad (discrepancia de firma o digest), ausencia de procedencia válida o riesgo inaceptable de vulnerabilidades bloquea el despliegue de forma automática, permitiéndose únicamente continuar si todos los controles son satisfactorios o si existe una excepción aprobada y limitada en el tiempo para un riesgo residual documentado. Finalmente, en entornos robóticos superar los controles de ciberseguridad de la cadena de suministro es una condición necesaria, pero no suficiente para desplegar en un robot físico, ya que sigue siendo imprescindible completar las validaciones de seguridad física (safety).
