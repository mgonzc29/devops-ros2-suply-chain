# devops-ros2-suply-chain

Se extrae el identificador criptográfico único (digest SHA-256) de la imagen de Docker de ROS 2 y se guarda en la variable IMAGE.   Esto garantiza que los siguientes análisis apunten exactamente a esa versión inmutable del contenedor, evitando que futuras actualizaciones bajo la misma etiqueta alteren los resultados.   

    miguel-gc@miguel-gc-IdeaPad-Gaming-3-15ACH6:~/MasterCiber/devSecOps/reposPract/pract2SupplyChain$ IMAGE=$(docker image inspect ros:jazzy-ros-base --format '{{index .RepoDigests 0}}') 
    echo "$IMAGE"
    ros@sha256:c7f97b40c5f31c00622bad14535a1fda6cc4d650f3c4c1b21e898cb68e68f75c

Utilizamos Trivy para auditar la seguridad de la imagen mediante análisis estático (SCA). El comando escanea tanto los paquetes del sistema operativo (ubuntu 24.04) como las dependencias de código (python-pkg) en busca de vulnerabilidades conocidas (CVE) y secretos expuestos. En este caso se muestra el comando que exporta dicha salida en formato JSON (trivy-report.json).

    miguel-gc@miguel-gc-IdeaPad-Gaming-3-15ACH6:~/MasterCiber/devSecOps/reposPract/pract2SupplyChain$ trivy image --format json --output trivy-report.json "$IMAGE"
    2026-12-02T12:23:31+01:00	INFO	[vuln] Vulnerability scanning is enabled
    2026-12-02T12:23:31+01:00	INFO	[secret] Secret scanning is enabled
    2026-12-02T12:23:31+01:00	INFO	[secret] If your scanning is slow, please try '--scanners vuln' to disable secret scanning
    2026-12-02T12:23:31+01:00	INFO	[secret] Please see https://trivy.dev/docs/v0.71/guide/scanner/secret#recommendation for faster secret detection
    2026-12-02T12:23:31+01:00	INFO	Detected OS	family="ubuntu" version="24.04"
    2026-12-02T12:23:31+01:00	INFO	[ubuntu] Detecting vulnerabilities...	os_version="24.04" pkg_num=463
    2026-12-02T12:23:31+01:00	INFO	Number of language-specific files	num=1
    2026-12-02T12:23:31+01:00	INFO	[python-pkg] Detecting vulnerabilities...

Se genera el SBOM (Software Bill of Materials) de la imagen con Syft, que inventaría todos los paquetes y componentes del contenedor (paquetes del SO, dependencias de lenguaje, ficheros, licencias, etc.) y lo exporta en formato CycloneDX JSON (estándar de OWASP) al fichero sbom.json. A continuación se ejecuta Grype sobre ese SBOM para detectar vulnerabilidades conocidas (CVE) en los paquetes inventariados: primero contra sbom:sbom.json para ver el resumen por consola y después exportando el informe completo en formato JSON (grype-report.json). El escaneo analiza la distro ubuntu 24.04 (paquetes deb) y las dependencias Python.

miguel-gc@miguel-gc-IdeaPad-Gaming-3-15ACH6:~/MasterCiber/devSecOps/reposPract/pract2SupplyChain$ syft "$IMAGE" -o cyclonedx-json > sbom.json
grype sbom:sbom.json
grype sbom:sbom.json -o json > grype-report.json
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

A continuación, se compara lo que hay en nuestra carpeta de trabajo con lo que hay dentro de la imagen de Docker de ROS 2 para ver qué diferencias existen.   Primero, se usa Syft para crear una lista de los componentes de nuestra carpeta (source-sbom.json) y, con jq, se saca solo el nombre y la versión de cada cosa a un archivo de texto (source.tsv). Se hace lo mismo con la imagen de Docker (image.tsv) y, por último, el comando diff compara los dos archivos y guarda las diferencias en diff-source-image.txt:   Bashsyft dir:. -o cyclonedx-json > resultados/source-sbom.json


miguel-gc@miguel-gc-IdeaPad-Gaming-3-15ACH6:~/MasterCiber/devSecOps/reposPract/pract2SupplyChain$ syft dir:. -o cyclonedx-json > resultados/source-sbom.json
jq -r '.components[]? | [.name, .version] | @tsv' resultados/source-sbom.json | sort -u > resultados/source.tsv
jq -r '.components[]? | [.name, .version] | @tsv' resultados/sbom.json | sort -u > resultados/image.tsv
diff -u resultados/source.tsv resultados/image.tsv > resultados/diff-source-image.txt

Como indica la práctica, este paso debe hacerse sobre la carpeta de nuestra aplicación y su imagen ya construida, porque la imagen base vacía no representa una aplicación real. Después, se cambia la versión de la librería PyYAML en el archivo requirements.txt (pasando de la versión [6.0.1] a la 6.0.2), se vuelve a generar la lista de componentes de la carpeta (source-v2.tsv) y se compara con la anterior (diff-update.txt):   Bashecho "PyYAML==6.0.2" > requirements.txt

miguel-gc@miguel-gc-IdeaPad-Gaming-3-15ACH6:~/MasterCiber/devSecOps/reposPract/pract2SupplyChain$ echo "PyYAML==6.0.2" > requirements.txt
syft dir:. -o cyclonedx-json > resultados/source-sbom-v2.json
jq -r '.components[]? | [.name, .version] | @tsv' resultados/source-sbom-v2.json | sort -u > resultados/source-v2.tsv
diff -u resultados/source.tsv resultados/source-v2.tsv > resultados/diff-update.txt


Ahora pasamos a firmar el inventario SBOM, lo que permite validarlo y comprobar su autenticidad. Esto es fundamental ya es el archivo sobre la que se toman decisiones de seguridad antes del despliegue.

miguel-gc@miguel-gc-IdeaPad-Gaming-3-15ACH6:~/MasterCiber/devSecOps/reposPract/pract2SupplyChain$ cosign generate-key-pair
cosign sign-blob --key cosign.key --bundle resultados/sbom.bundle.json resultados/sbom.json
cosign verify-blob --key cosign.pub --bundle resultados/sbom.bundle.json resultados/sbom.json
Enter password for private key: 
Enter password for private key again: 
Private key written to cosign.key
Public key written to cosign.pub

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

Ahora creamos una copia y alteramos su contenido. Una vez hecho esto comprobamos con la clave pública la validez y autenticidad del mismo, obteniendo efectivamente un error ya que ha sido modificado.

miguel-gc@miguel-gc-IdeaPad-Gaming-3-15ACH6:~/MasterCiber/devSecOps/reposPract/pract2SupplyChain$ cp resultados/sbom.json resultados/sbom-modified.json
echo 'Modified content' >> resultados/sbom-modified.json
cosign verify-blob --key claves/cosign.pub --bundle resultados/sbom.bundle.json resultados/sbom-modified.json
Error: error verifying bundle: matching bundle to payload: bundle="ed4c1167004ff372876d6534c77ba74afd23cc946098a705d37e03f825d0c3cc", payload="9ba4365343dc1af6193e3c71db6fbcff046a149427ca2c2eaa03d89dca1e71e0"
error during command execution: error verifying bundle: matching bundle to payload: bundle="ed4c1167004ff372876d6534c77ba74afd23cc946098a705d37e03f825d0c3cc", payload="9ba4365343dc1af6193e3c71db6fbcff046a149427ca2c2eaa03d89dca1e71e0"
miguel-gc@miguel-gc-IdeaPad-Gaming-3-15ACH6:~/MasterCiber/devSecOps/reposPract/pract2SupplyChain$

Una firma demuestra que un archivo no ha sido alterado, pero no explica cómo ni dónde se creó. Para cubrir esto se utiliza la procedencia de construcción (build provenance), un certificado firmado (attestation) que vincula el archivo generado con el código exacto (commit) y el flujo automático (workflow) que lo produjo.   Para probarlo en la práctica, se ha creado un archivo Python de ejemplo (robot_node.py) que simula un nodo básico de ROS 2. Después, se ha configurado un flujo de trabajo manual en GitHub Actions (.github/workflows/provenance.yml) con los permisos necesarios para leer el repositorio y emitir certificados de procedencia. Al ejecutarse, descarga el código, empaqueta robot_node.py en el archivo robot-demo.tar.gz, genera su certificado de origen y sube el resultado para poder verificarlo después. 

