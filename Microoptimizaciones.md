### Microoptimizaciones

- Removido ViewModelFactory y sustitudo por  by Views()
- Se eliminó clases y servicio sin uso (UploadFile)
- Se eliminó clases respuesta  de modelo del servicio consumido por retrofit 2.0
- Se eliminaron variables dentro inicializadas dentro de iteraciones
- Se agregó OnConflictStrategy para prevenir problemas durante la creación de los DAO
- Se agregó la cláusula order by para obtener útlimos resultados guardados
- Se agregó una la clase CommonUtil para la prevención de crear variables con el mismo valor
- Se utiliza el método fallbackToDestructiveMigration