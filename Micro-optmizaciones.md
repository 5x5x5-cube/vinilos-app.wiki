Se realizo llamado a DB interna dependiendo de la conectividad a internet, se hará llamado hacia el API

![image](https://github.com/user-attachments/assets/ba7d9cdf-a0e5-4bd1-ab09-a359f3f1e688)

Se actualizaron versiones a las versiones mas recientes:

`[versions]
agp = "8.9.2"
coilCompose = "2.4.0"
gradle = "8.9.2"
kotlin = "2.0.21"
coreKtx = "1.16.0"
junit = "4.13.2"
junitVersion = "1.2.1"
espressoCore = "3.6.1"
appcompat = "1.7.0"
lifecycleViewmodelCompose = "2.8.7"
material = "1.12.0"
materialIconsExtended = "1.7.8"
navigationComposeVersion = "2.8.9"
uiTestManifest = "1.8.0"
volley = "1.2.1"
constraintlayout = "2.2.1"
lifecycleLivedataKtx = "2.8.7"
lifecycleViewmodelKtx = "2.8.7"
navigationFragmentKtx = "2.8.9"
navigationUiKtx = "2.8.9"
lifecycleRuntimeKtx = "2.8.7"
activityCompose = "1.10.1"
composeBom = "2025.04.01"
activity = "1.10.1"
runtimeLivedata = "1.8.0"
navigationTesting = "2.8.9"
roomCommonJvm = "2.7.1"
roomRuntimeAndroid = "2.7.1"`

Se ejecuto Lint  y estos fueron los resultados:


Reporte:

Se borraron los archivos que ya no eran utilizados en la app.

Se borraron fragmentos, ya que no seran usados en nuestra app

Se removieron imports que ya no son usados en la app.

Se actualizaron dependencias a sus versiones mas optimizadas


