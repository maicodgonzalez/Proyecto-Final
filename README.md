# RappiPlus: análisis del desempeño del negocio

**Pregunta de negocio:** ¿Cómo evaluar la rentabilidad, la conversión y la retención de un servicio a partir de sus datos?

[Ver notebook](https://github.com/maicodgonzalez/Proyecto-Final/blob/main/S12%20Estudiante_Proyecto_Final.ipynb)

Proyecto formativo de análisis de datos que integra información de pedidos, catálogo, marketing, actividad de usuarios y un experimento de checkout.

## Alcance del análisis

- Revisión y limpieza de pedidos, productos y gasto en marketing.
- Cálculo de ingresos, costos y rentabilidad.
- Consultas SQL para estudiar el embudo y la retención por cohortes.
- Evaluación de un experimento A/B de interfaz de pago.
- Archivo de Power BI disponible para revisar la presentación del análisis.

## Resultado documentado del experimento

El notebook reporta una conversión del **15,69 %** en control y **16,29 %** en tratamiento, con **p = 0,4319**. Al nivel de significancia del 5 %, no se rechaza la hipótesis nula. La diferencia observada no basta para concluir que la nueva interfaz mejora la conversión.

Esto tampoco demuestra que las variantes sean equivalentes: para esa pregunta se necesita un diseño específico. Las cifras corresponden a la ejecución guardada en el notebook.

## Datos y herramientas

Se utilizan archivos del entorno formativo alojados en Practicum y tablas SQL de eventos, usuarios y actividad. Python: pandas, NumPy, Seaborn, Matplotlib, SciPy y SQLAlchemy. Visualización: Power BI.

## Revisión y reproducción

El notebook puede leerse directamente en GitHub. Para ejecutarlo, se necesita Jupyter, las bibliotecas indicadas, acceso a los CSV enlazados en el código y el entorno SQL configurado. La configuración de las tablas SQL y las versiones de dependencias aún deben documentarse para una reproducción independiente completa.

El archivo `.pbix` puede abrirse en Power BI Desktop; la actualización de sus datos puede requerir ajustar las rutas de origen. Su disponibilidad no implica que exista un dashboard público en línea.

## Limitaciones

Este caso formativo no representa resultados de una consultoría real. No atribuir causalidad a análisis observacionales de rentabilidad o retención. El experimento debe interpretarse junto con su diseño, tamaño de muestra y posibles sesgos.

## Archivo de Power BI

[Descargar o revisar el archivo del proyecto](https://github.com/maicodgonzalez/Proyecto-Final/blob/main/Proyecto_final_Maicod_Gonzalez.pbix).
