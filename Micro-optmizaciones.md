Se realizo llamado a DB interna dependiendo de la conectividad a internet, se hará llamado hacia el API

`suspend fun getAlbums(): List<Album> {
        var cached = albumDao.getAlbums()
        return if (cached.isNullOrEmpty()) {
            val cm =
                application.baseContext.getSystemService(Context.CONNECTIVITY_SERVICE) as ConnectivityManager
            if (cm.activeNetworkInfo?.type != ConnectivityManager.TYPE_WIFI && cm.activeNetworkInfo?.type != ConnectivityManager.TYPE_MOBILE) {
                emptyList()
            } else NetworkServiceAdapter.getInstance(application).getAlbums()
        } else cached
    }`

Esta es las optimizaciones sugeridas por lint Las verificaciones de análisis estático del código son las siguientes:



Reporte:

Se borraron los archivos que ya no eran utilizados en la app.
Se borraron fragmentos, ya que no seran usados en nuestra app
Se removieron imports que ya no son usados en la app.
Se actualizaron dependencias a sus versiones mas optimizadas


