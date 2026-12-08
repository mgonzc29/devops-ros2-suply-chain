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

