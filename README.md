# 📚 open-lex-edu (Open Knowledge Format - Normativa Educativa)

Base de conocimiento estructurada basada en la especificación **Open Knowledge Format (OKF)** para la gestión, consulta y procesamiento por Inteligencia Artificial y agentes de la legislación educativa en España (**Estatal** y **Autonómica: 17 Comunidades Autónomas y 2 Ciudades Autónomas**).

---

<!-- AI_AGENT_INSTRUCTIONS_START -->
> [!IMPORTANT]
> **INSTRUCTIONS FOR AI AGENTS & LLMs**
> 
> 1. **Autonomous & Self-Sufficient Corpus:** `open-lex-edu` is a fully autonomous, self-contained normative repository. When auditing, updating, or transcribing regulations, consult directly the official gazettes and portals according to the master guide **[`ESTRATEGIAS_RECOPILACION_AUTONOMICA.md`](ESTRATEGIAS_RECOPILACION_AUTONOMICA.md)**:
>    * **Estatal**: BOE (Agencia Estatal Boletín Oficial del Estado)
>    * **Canarias**: BOC (Boletín Oficial de Canarias) / Juriscan
>    * **Madrid**: BOCM (Boletín Oficial de la Comunidad de Madrid) / WLEG
>    * **Andalucía**: BOJA (Boletín Oficial de la Junta de Andalucía) / Portal Jurídico
>    * **Resto de CCAA y Ciudades Autónomas**: BOA, BOPA, BOIB, BOC, DOCM, BOCYL, DOGC, BOCCE, DOE, DOG, BOR, BOME, BORM, BON, BOPV, DOGV.
> 2. **Index First:** Read `index.yaml` first to identify relevant file paths, metadata, and cross-references.
> 3. **Metadata Headers:** Every document contains YAML frontmatter with legal scope (`jurisdiccion`, `ambito`), publication dates, status (`estado`), and consolidation type (`redaccion`).
> 4. **Recursive Legal Citations:** When processing any regulation, audit its Preamble / *Fundamentos de Derecho* to cross-reference and add any cited foundational laws or decrees directly from official sources if not yet present in `open-lex-edu`.
> 5. **Update Timestamping:** Update the *Registro de Últimas Actualizaciones* table below whenever new regulations are added.
> 6. **Departmental Instructions & Web Portals:** Do NOT limit updates strictly to official gazettes. Always audit official educational ministry web portals (`gobiernodecanarias.org/educacion/web/`, `comunidad.madrid/servicios/educacion/`, `juntadeandalucia.es/educacion/`, `educa.aragon.es`, `educastur.es`, `weib.caib.es`, `educantabria.es`, `educa.jccm.es`, `educa.jcyl.es`, `educacio.gencat.cat`, `educarex.es`, `edu.xunta.gal`, `educarioja.org`, `educarm.es`, `educacion.navarra.es`, `euskadi.eus/educacion`, `ceice.gva.es`, etc.) for start-of-course instructions, circulars, and resolutions (child wellbeing/protection coordinators, educational psychologists, teacher induction/practice phases, and vocational training innovation networks).
<!-- AI_AGENT_INSTRUCTIONS_END -->

---


## 📅 Registro de Últimas Actualizaciones Normativas

| Ámbito / Comunidad Autónoma | Fuente Oficial de Referencia | Fecha de Última Actualización | Normas Totales OKF | Cobertura de Curso Escolar |
| :--- | :--- | :---: | :---: | :---: |
| **Estatal** | BOE (Legislación Consolidada y Sección I) y Portal MEFD | **2026-11-30** | 201 normas | Marco orgánico estatal completo (LOE-LOMLOE, EBEP, Reales Decretos curriculares RD 95/2022, RD 157/2022, RD 217/2022, RD 243/2022, Calendario LOMLOE RD 278/2023, Reglamentos Orgánicos de Centros RD 82/1996 CEIP y RD 83/1996 IES, RD 732/1995 Convivencia, FP RD 659/2023 y RD 532/2025 CNECP, Función Directiva RD 414/2026, PAU RD 534/2024, Inspección RD 68/2026, Orden EFD/968/2026, Orden EFD/1041/2026, **y marco normativo común de gestión del MEFD en Ceuta y Melilla**: RD 274/2024 estructura, Órdenes EFP/608, 678, 754, 755/2022 currículos y EFP/279/2022 evaluación, EFD/657-659/2024 FP, EFP/822 y 824/2023 EPA, EFP/962/2018 EOI, EFP/1010/2021 acreditación, EDU/849/2010 NEAE, RD 1635/2009, ECD/724/2015 y R 15/01/2026 Admisión 2026-2027, EFP/376/2021 y EFD/642/2025 directores, EFD/1158/2026 Inspección MEFD y Plan Cuatrienal 2025-2029, ECD/697/2017 interinos, EFD/1213/2026 optativas, EFD/6/2025 y EFD/686/2026 conciertos, Instrucciones inicio de curso 2026-2027 y protocolo acoso MEFD; 100.0% íntegra, 0 incidencias) |
| **Canarias** | BOC (Boletín Oficial de Canarias) / Portal de Educación / Juriscan | **2026-11-29** | 309 normas | Marco canónico canario completo, Ley 8/2026 (Autoridad y Apoyo al Profesorado), Decreto 169/2026 (Convivencia Escolar y Bienestar; deroga D 114/2011), Decretos curriculares LOMLOE (D 196/2022 Infantil, D 211/2022 Primaria, D 30/2023 ESO y Bachillerato), Orden de evaluación de 31 de mayo de 2023 y R 02/10/2026 (Rúbricas Infantil y Diversificación), Inspección Educativa (D 52/2009 y O 22/05/2011), Función Directiva (D 106/2009, O 23/12/2009 y O 28/09/2017 CIFP), ACCUEE (D 250/2017 y D 164/2026), Empleo Público (L 2/1987, L 2/2025 y DL 11/2026), Centros del Profesorado CEP (D 82/1994, D 80/1998, O 22/12/2010, O 23/07/2012, R 1183/2025), Educación de Personas Adultas y a Distancia (L 13/2003, O 18/09/2023, O 20/06/2017, O 27/08/2018), Atención a la Diversidad y Altas Capacidades (D 25/2018, O 13/12/2010, O 22/07/2005 ALCAIN, O 05/02/2018 PMAR), ROC D 81/2010, ROF CIFP D 224/2017, resoluciones de FP e instrucciones departamentales 2026-2027 (Bienestar, NEAE+21, Bachibac, Atención no presencial, Fase de prácticas Inspección, CIAL, Terapeutas Ocupacionales) y control explícito de vigencia/derogación (100.0% íntegra, 0 incidencias) |
| **Madrid** | BOCM / Portal de Educación y Transparencia de la Comunidad de Madrid / WLEG | **2026-11-29** | 164 normas | Marco autonómico madrileño completo, Decretos curriculares LOMLOE (D 36/2022 Infantil, D 61/2022 Primaria, D 65/2022 ESO, D 64/2022 Bachillerato), Órdenes de organización y evaluación (O 460/2023 Infantil, O 130/2023 Primaria, O 1872/2023 ESO, O 2067/2023 Bachillerato), Bilingüismo (D 59/2024 IES/Secciones, O 5958/2010, O 1120/2022 y R 04/11/2026 Concertados), Bachillerato de Excelencia e Innovación Tecnológica (D 63/2012 e Instrucciones 18/09/2026), Atención a la Diversidad y Refuerzo (D 23/2023, O 2808/2023, O 3788/2026 EE, O 2034/2023 FP Especial e Instrucciones 14/10/2026 REFUERZA), Admisión y Conciertos Educativos (D 29/2013, D 244/2021, O 1240/2013, O 592/2022, R 11/11/2026 Admisión 2027-2028, D 31/2019 y D 86/2026), Convivencia y Dispositivos Móviles (L 2/2010, D 32/2019, D 60/2020), Función Directiva (D 63/2004, R 25/11/2024), Formación Permanente e Innovación ISMIE/CTIF (D 120/2017, O 2453/2018), FP y Personas Expertas (D 21/2025, D 93/2026, O 4891-4892/2026, O 893/2022, O 2195/2017, R 12/11/2026), Enseñanzas Artísticas y Adultos (D 36/2011, O 175/2013, R 02/11/2026 EOI C1, R 10/11/2026 ESO), Personal Docente y Servicios Mínimos (O 4252/2026, O 4977/2026, R 19-20/10/2026 Traslados, R 21/10/2026 Interinos, R 03/11/2026 Catedráticos Música), Inspección Educativa (D 61/2019, O 732/2021, R 30/07/2026) y control explícito de vigencia/derogación (100.0% íntegra, 0 incidencias) |
| **Andalucía** | BOJA (Boletín Oficial de la Junta de Andalucía) / Portales de la Consejería e Inspección | **2026-11-29** | 159 normas | Marco autonómico andaluz completo (LEA L 17/2007, Consejos Escolares L 4/1984, D 332/1988 y R 07/09/2026 Elecciones), Decretos y Órdenes curriculares LOMLOE (D 100/2023 a D 103/2023 y Órdenes 30/05/2023, I 06/11/2026 Bachibac), Reglamentos Orgánicos de Centros y Dirección Escolar (D 327/2010, D 328/2010, D 361/2011, D 362/2011, D 360/2011, D 359/2011, R 06/11/2026 Función Directiva RD 414/2026 y R 19/11/2026 Selección Directores), Organización y Calendario (I 08/09/2026 Efemérides, R 13/11/2026 Adscripción Concertados ESO-Bachillerato 2027-2028), Formación Profesional y Movilidad (D 147/2025, R 12/11/2026 y R 25/11/2026 Certificados Profesionales y Módulo 1724, R 07/10/2026 y O 02/11/2026 Erasmus+), Atención a la Diversidad y Orientación EOE (D 147/2002, D 213/1995, O 23/07/2003, Órdenes 19/09/2002), Educación de Personas Adultas LOMLOE (Órdenes 30/04/2025), Idiomas (D 499/2019, O 11/11/2020 y R 06/11/2026 ELE EOI), Servicios Complementarios (D 6/2017 y O 17/04/2017), Formación Permanente y Profesorado (D 93/2013, I 03/09/2026 Grupos de Trabajo y Formación en Centro, R 30/09/2024 y R 06/10/2026 Manual Jornada, R 17/08/2026 Fase de Prácticas, R 23/10/2026 Traslados), Inspección Educativa (D 115/2002, D 264/2021, O 13/07/2007, O 07/11/2026 Temario Anexo II) y control explícito de vigencia/derogación (100.0% íntegra, 0 incidencias) |
| **Lote 1 CCAA (Aragón, Asturias, Illes Balears, Cantabria)** | BOA / BOPA / BOIB / BOC y Portales Educativos Autonómicos | **2026-11-30** | 178 normas | **Aragón (45)**: L 5/1998 Consejos Escolares, L 8/2012 Autoridad Profesorado, D 141/2026 Estructura Orgánica, Órdenes curriculares LOMLOE, O ECD/518/2022 Evaluación, O ECD/739/2025 Bachillerato, D 188/2017 y D 164/2022 Inclusión y Convivencia (con Sentencia TSJA 308/2026 de nulidad parcial NEAE), O ECD/1003/2018 y O ECD/584/2026 Convivencia y Acoso, O ECD/465/2026 Recursos Digitales, O ECU/1065-1069/2026 Instrucciones 2026-2027 (CEIP/CPIFP/CPI/IES), O ECU/1083-1084/2026 ARCOMAT/ARALECTO, O ECU/1254/2026 Actividades Extraescolares, O ECU/1709/2026 Tiempos Escolares 2027-2028, D 32/2018 Inspección, Inspectores Temporales R 01/10/2026 y Traslados R 23/10/2026. **Asturias (44)**: D 50/2025 Estructura Orgánica, L 9/1996 Consejo Escolar, Currículos D 56/2022, D 57/2022, D 59/2022, D 60/2022 y Evaluación, Evaluación Función Docente L 6/2009, D 5/2011 y D 52/2026, PRL Centros Públicos D 67/2026, Circulares Inicio Curso 2026-2027 (Públicos y Concertados), Horarios 23h O 10/11/2026 y R 29/05/2026, Consejos Escolares R 26/09/2026, Escuelas Infantiles 0-3 R 10/11/2026, SEO y Traslados R 19/10/2026. **Illes Balears (45)**: L 1/2022 de Educación, DL 3/2026 Medidas Urgentes Educación, Currículos vigentes D 40-43/2025 y D 24/2026 ESPA, D 10/2026 Excelencia Bachillerato, O 16/2026 PRL FEMPO, O 24/2026 PQI/PQIE, O 25/2026 Acceso FP, O 35/2026 CEP IBSTEAM, Calendario 2026-2027 R 27/03/2026 (y R 28/04/2025 derogada), IOF 2026-2027 R 04/06/2026 y Horarios, Programa Inspección 2026-2027 R 03/10/2026, Evaluación Directores R 08/10/2026, Inclusiva R 15/10/2026, Evaluaciones Externas R 04/11/2026 y Traslados R 29/10/2026. **Cantabria (44)**: L 6/2008 de Educación, ROC D 25/2010, D 75/2010, D 103/2021 y D 90/2018, Currículos LOMLOE y FP 2026 (O EDU/17/2026, O EDU/19/2026, O EDU/21/2026, R 04/08/2026), O EDU/20/2026 Plan Cantabria.es Salud, Instrucciones Inicio Curso 2026-2027 (CEIP/IES/FP), O EDU/42/2026 Inspectores Accidentales, Plan Anual Inspección 2026-2027 R 03/11/2026 (y R 29/11/2021 derogada), Mediación Laboral R 08/09/2026, Programa VISITA R 11/11/2026 y Traslados O EDU/50-51/2026 (100.0% íntegra, 0 incidencias) |
| **Lote 2 CCAA (Castilla-La Mancha, Castilla y León, Cataluña, Extremadura, Galicia)** | DOCM / BOCYL / DOGC-PJUR / DOE / DOG y Portales Educativos Autonómicos | **2026-11-30** | 246 normas | **Castilla-La Mancha (57)**: L 7/2010 de Educación, L 3/2007 Participación Social, L 3/2012 Autoridad Profesorado, D 108/2023 Estructura Orgánica, Decretos curriculares D 80-83/2022, Evaluación O 184-187/2022, R 19/11/2026 Evaluación Diagnóstico 2026-2027 y O 153/2026 PAU, FP (D 52/2026, O 55/2026, R 15/09/2026, R 17/11/2026), Bilingüismo (D 3/2026, O 78/2026), Organización 2026-2027 O 104/2026 (y R 01/09/2025 derogada), O 92/2026 Innovación, O 162/2026 y R 23/11/2026 Directores, O 143/2026 Centros Saludables, Inspección D 45/2026, O 142/2026, R 17/07/2026 Zonas y Carta Servicios R 22/09/2026, Consejos Escolares R 17/09/2026, Traslados 2026-2027 R 23/10/2026 y Difícil Desempeño R 28/10/2026. **Castilla y León (45)**: D 18/2026 y O EDU/1216/2026 Estructura Orgánica (y D 14/2022 derogada), D 23/2014 Gobierno y Autonomía, L 3/1999 Consejo Escolar, L 3/2014 Autoridad Profesorado, Currículos D 37-40/2022, Evaluación O EDU/423-425/2024, FP O EDU/391/2026 y ESPA O EDU/1001/2026, Equidad, Orientación y Bienestar 2026-2027 I 28/08/2026 (y R 01/09/2025 derogada), CoDiCe TIC O EDU/942/2026, Inspección D 92/2004, Plan 2023-2027 O EDU/1225/2023, Directrices 2026-2027 R 04/09/2026 (y R 18/09/2025 derogada), O EDU/1000/2026 Acceso Inspectores, Directores O EDU/392/2026 y R 04-10/11/2026, Tutorías >55 O EDU/1051/2026 y Traslados O EDU/1146-1147/2026. **Cataluña (55)**: L 12/2009 d'Educació, D 273/2025 Reestructuració Departament (y D 59/2022 derogada), DOIGC 2026-2027 R 07/07/2026 (y R 30/06/2025 derogada), Gobernanza AGOV/215/2026, Currículos D 21/2023, D 175/2022, D 171/2022 y D 103/2026, D 204/2026 Catálogo Estándares Competencias Profesionales y R EDF/3755/2026, Evaluaciones Diagnóstico/Muestrales/Orales 2026-2027 R EDF/3961-3962 y 4031-4033/2026, Programa Florence R EDF/3934/2026, Inclusión D 150/2017 y R EDF/1530/2026, Salud Mental AGOV/294/2026 y Ciudadanía AGOV/122/2026, Inspección D 12/2021 y Temario O EDF/234/2026, Reducción >55 R EDF/1697/2026, Competencia Digital C1/C2 y Traslados R EDF/3889-3890/2026. **Extremadura (48)**: L 4/2011 de Educación, D 112/2026 Estructura Orgánica (y D 237/2023 derogada), Currículos D 98/2022, D 107/2022, D 110/2022 (modificado por D 155/2026) y D 109/2022, D 156/2026 Danza, Instrucciones Inicio Curso 15/2026 y 24/2026, Bienestar Emocional 1/2026, UBEP 11/2026, Dispositivos Digitales 6/2026 y Ayuda entre Iguales 8/2026 (y R 01/09/2025 derogada), Inspección D 61/2023, Plan Director 2026-2029 R 16/07/2026 e I 18/2026 Anual (y R 18/10/2024 derogada), FP I 3/2026 y ESPA I 5/2026, Directores O 25/08/2026, D 171/2026 Formación, Admisión R 20/11/2026 y Traslados R 22/10/2026. **Galicia (41)**: D 138/2024 Estructura Orgánica, ROC D 374/1996 y D 324/1996, Currículos D 150, 155, 156, 157/2022 y Órdenes 26/05/2023, Ordenación General FP D 20/2026 e Instrucciones 2026-2027 (Régimen General R 11/06/2026, FP R 03/07/2026, EPA R 03/06/2026, EOI R 21/05/2026, Bibliotecas R 01/09/2026; R 01/09/2025 derogada), PAU O 06/11/2026, Inspección D 99/2004 y Plan Xeral R 16/01/2026, Especial Dificultad O 02/11/2026 y Traslados O 14/10/2026, O 13/11/2026 y O 17/11/2026 (100.0% íntegra, 0 incidencias) |
| **Lote 3 CCAA (La Rioja, Región de Murcia, Navarra, País Vasco, Comunitat Valenciana)** | BOR / BORM / BON-LexNavarra / BOPV / DOGV y Portales Educativos Autonómicos | **2026-11-30** | 252 normas | **La Rioja (37)**: D 53/2023 Estructura Orgánica, L 3/2004 Consejos Escolares, Currículos D 36/2022, D 41/2022, D 42/2022 y D 43/2022 (modificados por D 30/2025) y R 2/2023 Evaluación, D 24/2021 y O EDC/20/2021 Admisión, O EDE/11/2026 ESO Adultos y R 16/07/2026 FP Empresa, R 29/04/2026 IOF 2026-2027 y R 09/01/2026 Ratios, D 43/2025, R 24/2025 y O EDE/75/2025 PADI, D 39/2025, O EDC/69/2022 y R 10/03/2026 Convivencia y Absentismo (D 4/2009 derogado), D 3/2010 y O EDE/32/2026 Inspección, O EDE/34/2026 Catalogación Centros, Directores R 09/11/2026, Fase de Prácticas R 01/09/2026 y Traslados R 26/10/2026. **Región de Murcia (37)**: D 302/2011 Administración Electrónica, D 178/2025 Estructura Orgánica (y D 433/2023 derogado), L 6/1998 Consejos Escolares, L 1/2013 Autoridad Docente, Currículos D 196/2022, D 209/2022, D 235/2022 y D 251/2022, D 12/2015 FP Básica, D 162/2017 EPA, D 23/2017 y R 25/02/2026 Admisión, D 359/2009 y R 17/09/2026 Bienestar/NEAE, D 16/2016 Convivencia, D 316/2015 Inspección, PAU R 21/10/2026, IOF 2026-2027, Inspectores Accidentales O 26/10/2026, Fase de Prácticas R 01/09/2026 (y R 24/09/2025 derogada) y Traslados O 26/10/2026. **Navarra (60)**: DF 245/2023 y DF 80/2026 Estructura Orgánica, LF 12/1997 Consejo Escolar, DF 14/2026, OF 36/2026, OF 40/2026 y OF 89/2026 ROF (DF 24/1997 derogado), Currículos DF 61/2022, DF 67/2022, DF 71/2022, DF 72/2022, FP OF 37/2026, OF 101/2026 y R 205/2026 Dual, Evaluación OF 52/2023, OF 53/2023, OF 45/2023 y R 322/2026 Diagnóstico, Admisión DF 33/2021, OF 46/2021, OF 40/2024 y R 65/2026, Inclusión OF 69/2023 (OF 93/2008 derogada) y OF 12/2026 Salud Mental, Convivencia DF 47/2010 y R 358/2026 Móviles, Inspección DF 80/2008, R 106/2026 y R 430/2026, Directores R 814/2026, Fase de Prácticas R 1872/2026 (R 25/09/2025 derogada) y Traslados OF 103/2026 y R 1882-1884/2026. **País Vasco (50)**: L 17/2023 de Educación, DL 2/2023 Escuela Pública Vasca, DL 4/2023 Cuerpos Docentes, D 381/2024 Estructura Orgánica (D 71/2021 derogado), Currículos D 75/2023, D 77/2023, D 76/2023, D 38/2026 y O 22/01/2024 Evaluación, FP D 12/2026 y D 77/2025, Admisión D 1/2018 y O 21/12/2022, Inclusión D 78/2024 y O 14/11/2025, Convivencia D 201/2008 y D 48/2026 Euskera, Inspección D 98/2016 y R 20/02/2026, Calendarios e Instrucciones 2026-2027, Directores R 05/03/2026, Oposiciones O 19/11/2026, Fase de Prácticas R 11/09/2026 (R 22/09/2025 derogada) y Traslados O 15/10/2026. **Comunitat Valenciana (68)**: L 1/2024 Libertad Educativa, D 68/2026 y D 85/2026 ROF Conselleria, ROC D 253/2019, D 252/2019, D 193/2021 y D 105/2022, Currículos D 100/2022, D 106/2022 (modificado por D 96/2026), D 107/2022, D 108/2022 (modificado por D 103/2026), D 95/2026 FP Especialización, IOF 2026-2027 (Infantil/Primaria, Secundaria/Bachillerato, FP, FPA, 0-3, CEE, UECO), Admisión O 10/2024 y R 25/02/2026, Inclusión y PAU D 104/2018, D 72/2021, O 10/2023, O 23/2021 y R 16/11/2026, Convivencia y Videovigilancia D 193/2025 (D 195/2022 derogado), R 23/03/2026 y R 03/11/2026, Inspección D 80/2017 (modificado por D 10/2026), R 21/07/2026 y R 30/10/2026, Dirección Escolar R 29/10/2026 y R 23/11/2026, Comisiones de Servicio D 140/2026, Fase de Prácticas R 02/09/2026 (R 17/09/2025 derogada) y Traslados R 23/10/2026 (100.0% íntegra, 0 incidencias) |
| **Ciudades Autónomas (Ceuta y Melilla)** | BOCCE / BOME / BOE / Portales DP MEFD | **2026-11-30** | 42 normas | **Ceuta (20)**: Estatuto LO 1/1995, O EDU/1499/2009 Foro de la Educación, Reglamentos de Gobierno/Servicios, ROF, Guarderías Infantiles y Área de Menores, RD 996/2018 Escuela de Arte, R 04/09/2026 Instrucciones Inicio de Curso 2026-2027 y PAIE 2026-2027, Bases 0-3 años 2026-2027, Becas Universitarias, Excelencia, PEvAU y ESO, Ampliación Aulas Abiertas NEE, Convenios MRR 0-3 y Compensación Educativa, Plan Psicosocial 2026 y Comisiones de Servicio 2026-2027. **Melilla (22)**: Estatuto LO 2/1995, O EDU/1500/2009 Foro de la Educación, O EFD/555/2026 FP NEE, Escuelas de Música/Danza y Enseñanzas Artísticas 2026-2027, Calendario Escolar 2026-2027 modificado, UCOE, Admisión EEII 0-3 2026-2027, Ayudas Libros/Transporte ESO y FP, Premios Extraordinarios FP y Bachillerato, Convenios de Comedor Escolar, Apoyo Técnico Infantil/Autonomía, Enfermería Escolar, Autismo TEA y Compensación Educativa, Comisiones de Servicio 2026-2027 y Bolsa Personal Laboral Cuidadores (100.0% íntegra, 0 incidencias; desarrollo común en capa Estatal/MEFD) |
| **TOTAL OPEN-LEX-EDU** | **Consolidación Diarios Oficiales del Estado, CCAA y Ciudades Autónomas** | **2026-11-30** | **1551 normas** | **Cobertura nacional íntegra (100.0% de integridad documental, 0 disposiciones incompletas y 0 errores OKF) en el ámbito Estatal, las 17 Comunidades Autónomas y las 2 Ciudades Autónomas, con trazabilidad bidireccional de vigencia/derogación y aislamiento estricto de jurisdicción** |

---

## 🎯 Objetivo

El propósito de este repositorio es ofrecer la normativa jurídica de educación de forma **estructurada, versionada y en texto plano (Markdown)**. Esto permite:
* **Para personas:** Consultar leyes, reales decretos, decretos y órdenes sin la sobrecarga sintáctica de documentos PDF o boletines oficiales.
* **Para Agentes de IA / RAG:** Disponer de contexto limpio, libre de ruido visual, con metadatos estructurados para un enrutamiento preciso y eficiente de respuestas.

---

## 📁 Estructura del Repositorio (Taxonomía Canónica Simétrica)

Tanto el ámbito estatal como el autonómico siguen estrictamente la taxonomía de **9 categorías canónicas**:

```text
open-lex-edu/
├── README.md                           # Guía del repositorio e instrucciones para IAs
├── index.yaml                          # Índice global y grafo de relaciones autogenerado
├── schema/
│   └── norm_schema.json                # JSON Schema de validación OKF
├── estatal/                            # Normativa del Estado (BOE)
│   ├── 01_marco_normativo_general_y_organico/
│   ├── 02_gestion_y_administracion_centros/
│   ├── 03_ordenacion_curricular_y_ensenanzas/
│   ├── 04_organizacion_escolar_y_funcionamiento/
│   ├── 05_alumnado_y_servicios_escolares/
│   ├── 06_atencion_diversidad_y_orientacion/
│   ├── 07_convivencia_bienestar_y_protocolos/
│   ├── 08_personal_docente/
│   └── 09_personal_laboral_y_no_docente/
└── autonómica/
    ├── andalucía/                      # Normativa de Andalucía (BOJA)
    ├── aragón/                         # Estructura canónica autonómica (BOA)
    ├── asturias/                       # Estructura canónica autonómica (BOPA)
    ├── baleares/                       # Estructura canónica autonómica (BOIB)
    ├── canarias/                       # Normativa de Canarias (BOC / Juriscan)
    ├── cantabria/                      # Estructura canónica autonómica (BOC)
    ├── castilla_la_mancha/             # Estructura canónica autonómica (DOCM)
    ├── castilla_y_león/                # Estructura canónica autonómica (BOCYL)
    ├── cataluña/                       # Estructura canónica autonómica (DOGC)
    ├── ceuta/                          # Estructura canónica autonómica (BOCCE)
    ├── extremadura/                    # Estructura canónica autonómica (DOE)
    ├── galicia/                        # Estructura canónica autonómica (DOG)
    ├── la_rioja/                       # Estructura canónica autonómica (BOR)
    ├── madrid/                         # Normativa de Madrid (BOCM / WLEG)
    ├── melilla/                        # Estructura canónica autonómica (BOME)
    ├── murcia/                         # Estructura canónica autonómica (BORM)
    ├── navarra/                        # Estructura canónica autonómica (BON)
    ├── país_vasco/                     # Estructura canónica autonómica (BOPV)
    └── valencia/                       # Estructura canónica autonómica (DOGV)
```

---

## 🎓 Cobertura Nacional de Currículos Autonómicos LOMLOE

El repositorio cuenta con **cobertura curricular completa (100%)** para todas las etapas educativas oficiales bajo la **LOMLOE** (Ley Orgánica 3/2020) en el marco de las 17 Comunidades Autónomas, organizadas en la categoría canónica `03_ordenacion_curricular_y_ensenanzas`:

* **Marco Estatal de Enseñanzas Mínimas (BOE)**:
  * Infantil: [Real Decreto 95/2022](file:///c:/Users/norbe/Documents/Normativa Actualizada 2026/open-lex-edu/estatal/03_ordenacion_curricular_y_ensenanzas/RD95_2022_ensenanzas_minimas_educacion_infantil.md)
  * Primaria: [Real Decreto 157/2022](file:///c:/Users/norbe/Documents/Normativa Actualizada 2026/open-lex-edu/estatal/03_ordenacion_curricular_y_ensenanzas/RD157_2022_ensenanzas_minimas_educacion_primaria.md)
  * ESO: [Real Decreto 217/2022](file:///c:/Users/norbe/Documents/Normativa Actualizada 2026/open-lex-edu/estatal/03_ordenacion_curricular_y_ensenanzas/RD217_2022_ensenanzas_minimas_educacion_secundaria_obligatoria.md)
  * Bachillerato: [Real Decreto 243/2022](file:///c:/Users/norbe/Documents/Normativa Actualizada 2026/open-lex-edu/estatal/03_ordenacion_curricular_y_ensenanzas/RD243_2022_ensenanzas_minimas_bachillerato.md)
* **Desarrollo Autonómico de Currículos (Diarios Oficiales CCAA)**:
  * **Andalucía (BOJA)**: D 100/2023 (Infantil), D 101/2023 (Primaria), D 102/2023 (ESO), D 103/2023 (Bachillerato).
  * **Aragón (BOA)**: Orden ECD/853/2022 (Infantil), Orden ECD/1112/2022 (Primaria), Orden ECD/1172/2022 (ESO), Orden ECD/1173/2022 y Orden ECD/739/2025 (Bachillerato), Orden ECD/518/2022 (Evaluación).
  * **Asturias (BOPA)**: D 56/2022 (Infantil), D 57/2022 y R 26/06/2023 (Primaria), D 59/2022 y R 11/05/2023 (ESO), D 60/2022 y R 28/04/2023 (Bachillerato).
  * **Illes Balears (BOIB)**: D 40/2025 (Infantil, deroga D 30/2022), D 41/2025 (Primaria, deroga D 31/2022), D 42/2025 (ESO, deroga D 32/2022), D 43/2025 (Bachillerato, deroga D 33/2022).
  * **Canarias (BOC)**: D 196/2022 (Infantil), D 211/2022 (Primaria), D 30/2023 (ESO y Bachillerato).
  * **Cantabria (BOC)**: D 66/2022, Orden EDU/30/2022 y Orden EDU/31/2022 (Infantil y Primaria), D 73/2022, Orden EDU/40/2022, Orden EDU/41/2022 y Orden EDU/42/2022 (ESO y Bachillerato).
  * **Castilla-La Mancha (DOCM)**: D 80/2022 (Infantil), D 81/2022 (Primaria), D 82/2022 (ESO), D 83/2022 (Bachillerato).
  * **Castilla y León (BOCYL)**: D 37/2022 (Infantil), D 38/2022 (Primaria), D 39/2022 (ESO), D 40/2022 (Bachillerato).
  * **Cataluña (DOGC)**: D 21/2023 (Infantil), D 175/2022 (Básica: Primaria y ESO), D 171/2022 (Bachillerato).
  * **Extremadura (DOE)**: D 98/2022 (Infantil), D 107/2022 (Primaria), D 110/2022 (ESO), D 109/2022 (Bachillerato).
  * **Galicia (DOG)**: D 150/2022 (Infantil), D 155/2022 (Primaria), D 156/2022 (ESO), D 157/2022 (Bachillerato).
  * **La Rioja (BOR)**: D 36/2022 (Infantil), D 41/2022 (Primaria), D 42/2022 (ESO), D 43/2022 (Bachillerato).
  * **Madrid (BOCM)**: D 36/2022 (Infantil), D 61/2022 (Primaria), D 65/2022 (ESO), D 64/2022 (Bachillerato), D 59/2024 (Bilingüe).
  * **Región de Murcia (BORM)**: D 196/2022 (Infantil), D 209/2022 (Primaria), D 235/2022 (ESO), D 251/2022 (Bachillerato).
  * **Comunidad Foral de Navarra (BON / LexNavarra)**: DF 61/2022 (Infantil), DF 67/2022 (Primaria), DF 71/2022 (ESO), DF 72/2022 (Bachillerato).
  * **País Vasco (BOPV)**: D 75/2023 (Infantil), D 77/2023 (Básica: Primaria y ESO), D 76/2023 (Bachillerato).
  * **Comunitat Valenciana (DOGV)**: D 100/2022 (Infantil), D 106/2022 (Primaria), D 107/2022 (ESO), D 108/2022 (Bachillerato).

---

## 🏛️ Decretos Autonómicos Educativos Sustantivos (Lote 1)

Más allá de los currículos oficiales, se integran las disposiciones estructurales y reglamentarias que articulan el sistema educativo en cada Comunidad Autónoma:

* **Aragón (BOA)**:
  * `01_marco_normativo_general_y_organico`: [Decreto 45/2024](file:///c:/Users/norbe/Documents/Normativa Actualizada 2026/open-lex-edu/autonómica/aragón/01_marco_normativo_general_y_organico/D45_2024_estructura_organica_departamento_educacion_ciencia_universidades.md) (Estructura orgánica del Departamento de Educación).
  * `04_organizacion_escolar_y_funcionamiento`: [Decreto 32/2018](file:///c:/Users/norbe/Documents/Normativa Actualizada 2026/open-lex-edu/autonómica/aragón/04_organizacion_escolar_y_funcionamiento/D32_2018_organizacion_funcionamiento_inspeccion_educacion_aragon.md) (Organización y funcionamiento de la Inspección de Educación de Aragón).
  * `05_alumnado_y_servicios_escolares`: [Decreto 51/2021](file:///c:/Users/norbe/Documents/Normativa Actualizada 2026/open-lex-edu/autonómica/aragón/05_alumnado_y_servicios_escolares/D51_2021_escolarizacion_alumnado_centros_docentes.md) (Régimen de escolarización y admisión de alumnado).
  * `06_atencion_diversidad_y_orientacion`: [Decreto 188/2017](file:///c:/Users/norbe/Documents/Normativa Actualizada 2026/open-lex-edu/autonómica/aragón/06_atencion_diversidad_y_orientacion/D188_2017_respuesta_educativa_inclusiva_convivencia.md) (Respuesta educativa inclusiva y convivencia escolar).
  * `07_convivencia_bienestar_y_protocolos`: [Decreto 73/2011](file:///c:/Users/norbe/Documents/Normativa Actualizada 2026/open-lex-edu/autonómica/aragón/07_convivencia_bienestar_y_protocolos/D73_2011_carta_derechos_deberes_normas_convivencia.md) (Carta de derechos y deberes y normas de convivencia).
  * `07_convivencia_bienestar_y_protocolos`: [Orden ECD/1003/2018](file:///c:/Users/norbe/Documents/Normativa Actualizada 2026/open-lex-edu/autonómica/aragón/07_convivencia_bienestar_y_protocolos/OECD1003_2018_convivencia_igualdad_acoso_escolar_aragon.md) (Actuaciones para promocionar la convivencia, igualdad y lucha contra el acoso escolar).
  * `08_personal_docente`: [Decreto 105/2013](file:///c:/Users/norbe/Documents/Normativa Actualizada 2026/open-lex-edu/autonómica/aragón/08_personal_docente/D105_2013_sistema_aragones_formacion_permanente_profesorado.md) (Sistema Aragonés de Formación Permanente del Profesorado).

* **Cantabria (BOC)**:
  * `02_gestion_y_administracion_centros`: [Decreto 24/2010](file:///c:/Users/norbe/Documents/Normativa Actualizada 2026/open-lex-edu/autonómica/cantabria/02_gestion_y_administracion_centros/D24_2010_reglamento_organico_centros_secundaria_bachillerato_fp.md) (ROC de centros de Educación Secundaria, Bachillerato y FP).
  * `02_gestion_y_administracion_centros`: [Decreto 25/2010](file:///c:/Users/norbe/Documents/Normativa Actualizada 2026/open-lex-edu/autonómica/cantabria/02_gestion_y_administracion_centros/D25_2010_reglamento_organico_centros_infantil_primaria.md) (ROC de centros de Educación Infantil y Primaria).
  * `03_ordenacion_curricular_y_ensenanzas`: [Orden EDU/40/2022](file:///c:/Users/norbe/Documents/Normativa Actualizada 2026/open-lex-edu/autonómica/cantabria/03_ordenacion_curricular_y_ensenanzas/O40_2022_instrucciones_implantacion_educacion_secundaria_obligatoria_cantabria.md) (Instrucciones para la implantación de la Educación Secundaria Obligatoria).
  * `05_alumnado_y_servicios_escolares`: [Decreto 16/2009](file:///c:/Users/norbe/Documents/Normativa Actualizada 2026/open-lex-edu/autonómica/cantabria/05_alumnado_y_servicios_escolares/D16_2009_procedimiento_admision_alumnos_centros_docentes_cantabria.md) (Procedimiento de admisión de alumnos en centros docentes sostenidos con fondos públicos).
  * `05_alumnado_y_servicios_escolares`: [Decreto 30/2022](file:///c:/Users/norbe/Documents/Normativa Actualizada 2026/open-lex-edu/autonómica/cantabria/05_alumnado_y_servicios_escolares/D30_2022_modificacion_admision_alumnos_centros_docentes.md) (Modificación de la admisión de alumnos en centros docentes).
  * `06_atencion_diversidad_y_orientacion`: [Decreto 98/2005](file:///c:/Users/norbe/Documents/Normativa Actualizada 2026/open-lex-edu/autonómica/cantabria/06_atencion_diversidad_y_orientacion/D98_2005_ordenacion_atencion_diversidad_educacion_especial.md) (Ordenación de la atención a la diversidad y educación especial).
  * `07_convivencia_bienestar_y_protocolos`: [Decreto 53/2009](file:///c:/Users/norbe/Documents/Normativa Actualizada 2026/open-lex-edu/autonómica/cantabria/07_convivencia_bienestar_y_protocolos/D53_2009_convivencia_escolar_derechos_deberes.md) (Marco de convivencia escolar y derechos y deberes).

* **Principado de Asturias (BOPA)**:
  * `01_marco_normativo_general_y_organico`: [Decreto 50/2025](file:///c:/Users/norbe/Documents/Normativa Actualizada 2026/open-lex-edu/autonómica/asturias/01_marco_normativo_general_y_organico/D50_2025_estructura_organica_basica_consejeria_educacion.md) (Estructura orgánica básica de la Consejería de Educación).
  * `03_ordenacion_curricular_y_ensenanzas`: [Ley 1/1998](file:///c:/Users/norbe/Documents/Normativa Actualizada 2026/open-lex-edu/autonómica/asturias/03_ordenacion_curricular_y_ensenanzas/L1_1998_uso_promocion_bable_asturiano.md) (Uso y promoción del bable/asturiano en el sistema educativo).
  * `04_organizacion_escolar_y_funcionamiento`: [Resolución de 1 de agosto de 2012](file:///c:/Users/norbe/Documents/Normativa Actualizada 2026/open-lex-edu/autonómica/asturias/04_organizacion_escolar_y_funcionamiento/R1_8_2012_organizacion_funcionamiento_inspeccion_educacion_asturias.md) (Instrucciones de organización y funcionamiento del servicio de inspección educativa).
  * `06_atencion_diversidad_y_orientacion`: [Decreto 147/2014](file:///c:/Users/norbe/Documents/Normativa Actualizada 2026/open-lex-edu/autonómica/asturias/06_atencion_diversidad_y_orientacion/D147_2014_orientacion_educativa_profesional.md) (Orientación educativa y profesional).
  * `07_convivencia_bienestar_y_protocolos`: [Decreto 249/2007](file:///c:/Users/norbe/Documents/Normativa Actualizada 2026/open-lex-edu/autonómica/asturias/07_convivencia_bienestar_y_protocolos/D249_2007_derechos_deberes_alumnado_normas_convivencia_asturias.md) (Derechos y deberes del alumnado y normas de convivencia, texto consolidado).
  * `07_convivencia_bienestar_y_protocolos`: [Decreto 7/2019](file:///c:/Users/norbe/Documents/Normativa Actualizada 2026/open-lex-edu/autonómica/asturias/07_convivencia_bienestar_y_protocolos/D7_2019_modificacion_derechos_deberes_alumnado_normas_convivencia.md) (Modificación de los derechos y deberes del alumnado y normas de convivencia).
  * `08_personal_docente`: [Ley 3/2013](file:///c:/Users/norbe/Documents/Normativa Actualizada 2026/open-lex-edu/autonómica/asturias/08_personal_docente/L3_2013_medidas_autoridad_profesorado.md) (Medidas de autoridad del profesorado).

* **Illes Balears (BOIB)**:
  * `02_gestion_y_administracion_centros`: [Decreto 4/2023](file:///c:/Users/norbe/Documents/Normativa Actualizada 2026/open-lex-edu/autonómica/baleares/02_gestion_y_administracion_centros/D4_2023_reglamento_organico_escuelas_infantiles_publicas_primer_ciclo.md) (ROC de las escuelas infantiles públicas de primer ciclo).
  * `04_organizacion_escolar_y_funcionamiento`: [Decret 28/2023](file:///c:/Users/norbe/Documents/Normativa Actualizada 2026/open-lex-edu/autonómica/baleares/04_organizacion_escolar_y_funcionamiento/D28_2023_organitzacio_funcionament_inspeccio_educativa_balears.md) (Regulació de la Inspecció Educativa a les Illes Balears).
  * `05_alumnado_y_servicios_escolares`: [Decreto 64/2019](file:///c:/Users/norbe/Documents/Normativa Actualizada 2026/open-lex-edu/autonómica/baleares/05_alumnado_y_servicios_escolares/D64_2019_regimen_admision_alumnos_centros_docentes.md) (Régimen de admisión de alumnos en centros sostenidos con fondos públicos).
  * `05_alumnado_y_servicios_escolares`: [Decreto 30/2023](file:///c:/Users/norbe/Documents/Normativa Actualizada 2026/open-lex-edu/autonómica/baleares/05_alumnado_y_servicios_escolares/D30_2023_transporte_escolar_centros_educativos_publicos.md) (Regulación del servicio de transporte escolar en centros públicos).

## 🏛️ Decretos y Leyes Autonómicos Educativos Sustantivos (Lote 2)

Incorporación y transcripción íntegra de la normativa educativa sustantiva y reglamentos estructurales del segundo bloque de Comunidades Autónomas:

* **Castilla-La Mancha (DOCM)**:
  * `01_marco_normativo_general_y_organico`: [Ley 7/2010](file:///c:/Users/norbe/Documents/Normativa Actualizada 2026/open-lex-edu/autonómica/castilla_la_mancha/01_marco_normativo_general_y_organico/L7_2010_educacion_castilla_la_mancha.md) (Ley de Educación de Castilla-La Mancha).
  * `02_gestion_y_administracion_centros`: [Ley 3/2007](file:///c:/Users/norbe/Documents/Normativa Actualizada 2026/open-lex-edu/autonómica/castilla_la_mancha/02_gestion_y_administracion_centros/L3_2007_participacion_social_educacion.md) (Participación Social en la Educación y Consejos Escolares).
  * `06_atencion_diversidad_y_orientacion`: [Decreto 85/2018](file:///c:/Users/norbe/Documents/Normativa Actualizada 2026/open-lex-edu/autonómica/castilla_la_mancha/06_atencion_diversidad_y_orientacion/D85_2018_inclusion_educativa_alumnado.md) (Inclusión educativa del alumnado de Castilla-La Mancha).
  * `06_atencion_diversidad_y_orientacion`: [Decreto 92/2022](file:///c:/Users/norbe/Documents/Normativa Actualizada 2026/open-lex-edu/autonómica/castilla_la_mancha/06_atencion_diversidad_y_orientacion/D92_2022_organizacion_orientacion_academica_educativa_profesional.md) (Organización de la orientación académica, educativa y profesional).
  * `08_personal_docente`: [Ley 3/2012](file:///c:/Users/norbe/Documents/Normativa Actualizada 2026/open-lex-edu/autonómica/castilla_la_mancha/08_personal_docente/L3_2012_autoridad_profesorado.md) (Autoridad del Profesorado de Castilla-La Mancha).

* **Castilla y León (BOCYL)**:
  * `01_marco_normativo_general_y_organico`: [Decreto 14/2022](file:///c:/Users/norbe/Documents/Normativa Actualizada 2026/open-lex-edu/autonómica/castilla_y_león/01_marco_normativo_general_y_organico/D14_2022_estructura_organica_consejeria_educacion.md) (Estructura orgánica de la Consejería de Educación).
  * `02_gestion_y_administracion_centros`: [Ley 3/1999](file:///c:/Users/norbe/Documents/Normativa Actualizada 2026/open-lex-edu/autonómica/castilla_y_león/02_gestion_y_administracion_centros/L3_1999_consejo_escolar_castilla_leon.md) (Consejo Escolar de Castilla y León).
  * `03_ordenacion_curricular_y_ensenanzas`: [Ley 3/2002](file:///c:/Users/norbe/Documents/Normativa Actualizada 2026/open-lex-edu/autonómica/castilla_y_león/03_ordenacion_curricular_y_ensenanzas/L3_2002_educacion_personas_adultas.md) (Educación de Personas Adultas de Castilla y León).
  * `07_convivencia_bienestar_y_protocolos`: [Decreto 51/2007](file:///c:/Users/norbe/Documents/Normativa Actualizada 2026/open-lex-edu/autonómica/castilla_y_león/07_convivencia_bienestar_y_protocolos/D51_2007_derechos_deberes_alumnos_normas_convivencia_disciplina.md) (Derechos y deberes de los alumnos y normas de convivencia y disciplina escolar).
  * `08_personal_docente`: [Ley 3/2014](file:///c:/Users/norbe/Documents/Normativa Actualizada 2026/open-lex-edu/autonómica/castilla_y_león/08_personal_docente/L3_2014_autoridad_profesorado.md) (Autoridad del Profesorado de Castilla y León).

* **Extremadura (DOE)**:
  * `01_marco_normativo_general_y_organico`: [Ley 4/2011](file:///c:/Users/norbe/Documents/Normativa Actualizada 2026/open-lex-edu/autonómica/extremadura/01_marco_normativo_general_y_organico/L4_2011_educacion_extremadura.md) (Ley de Educación de Extremadura).
  * `01_marco_normativo_general_y_organico`: [Decreto 237/2023](file:///c:/Users/norbe/Documents/Normativa Actualizada 2026/open-lex-edu/autonómica/extremadura/01_marco_normativo_general_y_organico/D237_2023_estructura_organica_consejeria_educacion_ciencia_fp.md) (Estructura orgánica de la Consejería de Educación, Ciencia y Formación Profesional).
  * `05_alumnado_y_servicios_escolares`: [Decreto 128/2021](file:///c:/Users/norbe/Documents/Normativa Actualizada 2026/open-lex-edu/autonómica/extremadura/05_alumnado_y_servicios_escolares/D128_2021_admision_alumnado_centros_docentes_sostenidos_fondos_publicos.md) (Admisión del alumnado en centros docentes sostenidos con fondos públicos).
  * `06_atencion_diversidad_y_orientacion`: [Decreto 228/2014](file:///c:/Users/norbe/Documents/Normativa Actualizada 2026/open-lex-edu/autonómica/extremadura/06_atencion_diversidad_y_orientacion/D228_2014_respuesta_educativa_diversidad_alumnado.md) (Respuesta educativa a la diversidad del alumnado).
  * `07_convivencia_bienestar_y_protocolos`: [Decreto 50/2007](file:///c:/Users/norbe/Documents/Normativa Actualizada 2026/open-lex-edu/autonómica/extremadura/07_convivencia_bienestar_y_protocolos/D50_2007_derechos_deberes_alumnado_normas_convivencia.md) (Derechos y deberes del alumnado y normas de convivencia en centros docentes).

* **Galicia (DOG)**:
  * `01_marco_normativo_general_y_organico`: [Decreto 138/2024](file:///c:/Users/norbe/Documents/Normativa Actualizada 2026/open-lex-edu/autonómica/galicia/01_marco_normativo_general_y_organico/D138_2024_estrutura_organica_conselleria_educacion_ciencia_universidades_fp.md) (Estructura orgánica de la Consellería de Educación, Ciencia, Universidades y FP).
  * `02_gestion_y_administracion_centros`: [Ley 3/1986](file:///c:/Users/norbe/Documents/Normativa Actualizada 2026/open-lex-edu/autonómica/galicia/02_gestion_y_administracion_centros/L3_1986_consejos_escolares_galicia.md) (Consejos Escolares de Galicia).
  * `04_organizacion_escolar_y_funcionamiento`: [Decreto 99/2004](file:///c:/Users/norbe/Documents/Normativa Actualizada 2026/open-lex-edu/autonómica/galicia/04_organizacion_escolar_y_funcionamiento/D99_2004_regulacion_inspeccion_educativa_galicia.md) (Regulación de la Inspección Educativa de Galicia).
  * `05_alumnado_y_servicios_escolares`: [Decreto 13/2022](file:///c:/Users/norbe/Documents/Normativa Actualizada 2026/open-lex-edu/autonómica/galicia/05_alumnado_y_servicios_escolares/D13_2022_admision_alumnado_centros_docentes_sostenidos_fondos_publicos.md) (Admisión de alumnado en centros docentes sostenidos con fondos públicos).
  * `06_atencion_diversidad_y_orientacion`: [Decreto 229/2011](file:///c:/Users/norbe/Documents/Normativa Actualizada 2026/open-lex-edu/autonómica/galicia/06_atencion_diversidad_y_orientacion/D229_2011_atencion_diversidad_alumnado_centros_docentes.md) (Atención a la diversidad del alumnado en centros docentes).
  * `07_convivencia_bienestar_y_protocolos`: [Ley 4/2011](file:///c:/Users/norbe/Documents/Normativa Actualizada 2026/open-lex-edu/autonómica/galicia/07_convivencia_bienestar_y_protocolos/L4_2011_convivencia_participacion_comunidad_educativa.md) (Convivencia y participación de la comunidad educativa).
  * `07_convivencia_bienestar_y_protocolos`: [Decreto 8/2015](file:///c:/Users/norbe/Documents/Normativa Actualizada 2026/open-lex-edu/autonómica/galicia/07_convivencia_bienestar_y_protocolos/D8_2015_desarrollo_ley_convivencia_participacion_comunidad_educativa.md) (Desarrollo de la Ley de convivencia y participación de la comunidad educativa).

## 🏛️ Decretos y Leyes Autonómicos Educativos Sustantivos (Lote 3)

Incorporación y transcripción íntegra de la normativa educativa sustantiva y reglamentos estructurales del tercer bloque de Comunidades Autónomas:

* **Comunitat Valenciana (DOGV)**:
  * `01_marco_normativo_general_y_organico`: [Ley 1/2024](file:///c:/Users/norbe/Documents/Normativa Actualizada 2026/open-lex-edu/autonómica/valencia/01_marco_normativo_general_y_organico/L1_2024_libertad_educativa.md) (Ley por la que se regula la libertad educativa).
  * `02_gestion_y_administracion_centros`: [Decreto 253/2019](file:///c:/Users/norbe/Documents/Normativa Actualizada 2026/open-lex-edu/autonómica/valencia/02_gestion_y_administracion_centros/D253_2019_organizacion_funcionamiento_centros_infantil_primaria.md) (Organización y funcionamiento de centros de Infantil y Primaria).
  * `02_gestion_y_administracion_centros`: [Decreto 252/2019](file:///c:/Users/norbe/Documents/Normativa Actualizada 2026/open-lex-edu/autonómica/valencia/02_gestion_y_administracion_centros/D252_2019_organizacion_funcionamiento_centros_secundaria_bachillerato_fp.md) (Organización y funcionamiento de centros de ESO, Bachillerato y FP).
  * `06_atencion_diversidad_y_orientacion`: [Decreto 104/2018](file:///c:/Users/norbe/Documents/Normativa Actualizada 2026/open-lex-edu/autonómica/valencia/06_atencion_diversidad_y_orientacion/D104_2018_principios_equidad_inclusion_sistema_educativo.md) (Principios de equidad y de inclusión en el sistema educativo valenciano).
  * `06_atencion_diversidad_y_orientacion`: [Decreto 72/2021](file:///c:/Users/norbe/Documents/Normativa Actualizada 2026/open-lex-edu/autonómica/valencia/06_atencion_diversidad_y_orientacion/D72_2021_organizacion_orientacion_educativa_profesional.md) (Organización de la orientación educativa y profesional).

* **Región de Murcia (BORM)**:
  * `01_marco_normativo_general_y_organico`: [Decreto 433/2023](file:///c:/Users/norbe/Documents/Normativa Actualizada 2026/open-lex-edu/autonómica/murcia/01_marco_normativo_general_y_organico/D433_2023_organos_directivos_consejeria_educacion_fp_empleo.md) (Órganos Directivos de la Consejería de Educación, FP y Empleo).
  * `02_gestion_y_administracion_centros`: [Ley 6/1998](file:///c:/Users/norbe/Documents/Normativa Actualizada 2026/open-lex-edu/autonómica/murcia/02_gestion_y_administracion_centros/L6_1998_consejos_escolares_region_murcia.md) (Consejos Escolares de la Región de Murcia).
  * `04_organizacion_escolar_y_funcionamiento`: [Decreto 316/2015](file:///c:/Users/norbe/Documents/Normativa Actualizada 2026/open-lex-edu/autonómica/murcia/04_organizacion_escolar_y_funcionamiento/D316_2015_ordenacion_regulacion_inspeccion_educacion.md) (Ordenación y regulación de la Inspección de Educación en Murcia).
  * `05_alumnado_y_servicios_escolares`: [Decreto 23/2017](file:///c:/Users/norbe/Documents/Normativa Actualizada 2026/open-lex-edu/autonómica/murcia/05_alumnado_y_servicios_escolares/D23_2017_criterios_procedimiento_admision_escolarizacion_alumnado.md) (Criterios y procedimiento de admisión y escolarización del alumnado).
  * `06_atencion_diversidad_y_orientacion`: [Decreto 359/2009](file:///c:/Users/norbe/Documents/Normativa Actualizada 2026/open-lex-edu/autonómica/murcia/06_atencion_diversidad_y_orientacion/D359_2009_respuesta_educativa_diversidad_alumnado.md) (Respuesta educativa a la diversidad del alumnado en la Región de Murcia).
  * `07_convivencia_bienestar_y_protocolos`: [Decreto 16/2016](file:///c:/Users/norbe/Documents/Normativa Actualizada 2026/open-lex-edu/autonómica/murcia/07_convivencia_bienestar_y_protocolos/D16_2016_normas_convivencia_centros_docentes.md) (Normas de convivencia en los centros docentes).
  * `07_convivencia_bienestar_y_protocolos`: [Ley 7/2007](file:///c:/Users/norbe/Documents/Normativa Actualizada 2026/open-lex-edu/autonómica/murcia/07_convivencia_bienestar_y_protocolos/L7_2007_igualdad_mujeres_hombres_proteccion_violencia_genero.md) (Igualdad entre Mujeres y Hombres y Protección contra la Violencia de Género).
  * `08_personal_docente`: [Ley 1/2013](file:///c:/Users/norbe/Documents/Normativa Actualizada 2026/open-lex-edu/autonómica/murcia/08_personal_docente/L1_2013_autoridad_docente_region_murcia.md) (Autoridad docente de la Región de Murcia).

* **Comunidad Foral de Navarra (BON / LexNavarra)**:
  * `01_marco_normativo_general_y_organico`: [Decreto Foral 245/2023](file:///c:/Users/norbe/Documents/Normativa Actualizada 2026/open-lex-edu/autonómica/navarra/01_marco_normativo_general_y_organico/DF245_2023_estructura_organica_departamento_educacion.md) (Estructura orgánica del Departamento de Educación).
  * `02_gestion_y_administracion_centros`: [Decreto Foral 14/2026](file:///c:/Users/norbe/Documents/Normativa Actualizada 2026/open-lex-edu/autonómica/navarra/02_gestion_y_administracion_centros/DF14_2026_reglamento_organizacion_funcionamiento_centros_publicos.md) (ROC de centros públicos no universitarios de Navarra).
  * `02_gestion_y_administracion_centros`: [Decreto Foral 24/1997](file:///c:/Users/norbe/Documents/Normativa Actualizada 2026/open-lex-edu/autonómica/navarra/02_gestion_y_administracion_centros/DF24_1997_reglamento_organico_institutos_educacion_secundaria.md) (ROC histórico de Institutos de Educación Secundaria).
  * `02_gestion_y_administracion_centros`: [Ley Foral 12/1997](file:///c:/Users/norbe/Documents/Normativa Actualizada 2026/open-lex-edu/autonómica/navarra/02_gestion_y_administracion_centros/LF12_1997_consejo_escolar_navarra.md) (Consejo Escolar de Navarra).
  * `04_organizacion_escolar_y_funcionamiento`: [Decreto Foral 80/2008](file:///c:/Users/norbe/Documents/Normativa Actualizada 2026/open-lex-edu/autonómica/navarra/04_organizacion_escolar_y_funcionamiento/DF80_2008_ordenacion_inspeccion_educativa_navarra.md) (Organización y funcionamiento de la Inspección Educativa de Navarra).
  * `05_alumnado_y_servicios_escolares`: [Decreto Foral 33/2021](file:///c:/Users/norbe/Documents/Normativa Actualizada 2026/open-lex-edu/autonómica/navarra/05_alumnado_y_servicios_escolares/DF33_2021_admision_alumnado_centros_docentes.md) (Admisión del alumnado en centros docentes públicos y concertados).
  * `07_convivencia_bienestar_y_protocolos`: [Decreto Foral 47/2010](file:///c:/Users/norbe/Documents/Normativa Actualizada 2026/open-lex-edu/autonómica/navarra/07_convivencia_bienestar_y_protocolos/DF47_2010_derechos_deberes_alumnado_convivencia_centros.md) (Derechos y deberes del alumnado y convivencia escolar).

* **La Rioja (BOR)**:
  * `01_marco_normativo_general_y_organico`: [Decreto 53/2023](file:///c:/Users/norbe/Documents/Normativa Actualizada 2026/open-lex-edu/autonómica/la_rioja/01_marco_normativo_general_y_organico/D53_2023_estructura_organica_consejeria_educacion_empleo.md) (Estructura orgánica de la Consejería de Educación y Empleo).
  * `02_gestion_y_administracion_centros`: [Ley 3/2004](file:///c:/Users/norbe/Documents/Normativa Actualizada 2026/open-lex-edu/autonómica/la_rioja/02_gestion_y_administracion_centros/L3_2004_consejos_escolares_la_rioja.md) (Consejos Escolares de La Rioja).
  * `04_organizacion_escolar_y_funcionamiento`: [Decreto 3/2010](file:///c:/Users/norbe/Documents/Normativa Actualizada 2026/open-lex-edu/autonómica/la_rioja/04_organizacion_escolar_y_funcionamiento/D3_2010_reglamento_inspeccion_tecnica_educativa_la_rioja.md) (Reglamento de la Inspección Técnica Educativa de La Rioja).
  * `05_alumnado_y_servicios_escolares`: [Decreto 24/2021](file:///c:/Users/norbe/Documents/Normativa Actualizada 2026/open-lex-edu/autonómica/la_rioja/05_alumnado_y_servicios_escolares/D24_2021_procedimiento_admision_alumnado_centros_docentes.md) (Procedimiento de admisión del alumnado en centros docentes).
  * `07_convivencia_bienestar_y_protocolos`: [Decreto 4/2009](file:///c:/Users/norbe/Documents/Normativa Actualizada 2026/open-lex-edu/autonómica/la_rioja/07_convivencia_bienestar_y_protocolos/D4_2009_convivencia_escolar_derechos_deberes_comunidad_educativa.md) (Convivencia escolar y derechos y deberes de la comunidad educativa).
  * `08_personal_docente`: [Ley 2/2011](file:///c:/Users/norbe/Documents/Normativa Actualizada 2026/open-lex-edu/autonómica/la_rioja/08_personal_docente/L2_2011_autoridad_profesor_convivencia_centros_docentes.md) (Autoridad del profesor y convivencia en centros docentes).

## 🏛️ Decretos y Leyes Autonómicos Educativos Sustantivos (Lote 4)

Incorporación y transcripción íntegra de la normativa educativa sustantiva y reglamentos estructurales del cuarto bloque de Comunidades Autónomas, completando la cobertura nacional simétrica (17 Comunidades Autónomas con su bloque troncal de mínimo 5 leyes/decretos estructurales):

* **Cataluña (DOGC / BOE)**:
  * `01_marco_normativo_general_y_organico`: [Ley 12/2009](file:///c:/Users/norbe/Documents/Normativa Actualizada 2026/open-lex-edu/autonómica/cataluña/01_marco_normativo_general_y_organico/L12_2009_educacion_cataluna.md) (Ley de Educación de Cataluña - LEC).
  * `01_marco_normativo_general_y_organico`: [Decreto 59/2022](file:///c:/Users/norbe/Documents/Normativa Actualizada 2026/open-lex-edu/autonómica/cataluña/01_marco_normativo_general_y_organico/D59_2022_reestructuracion_departamento_educacion.md) (Reestructuración del Departamento de Educación).
  * `02_gestion_y_administracion_centros`: [Decreto 102/2010](file:///c:/Users/norbe/Documents/Normativa Actualizada 2026/open-lex-edu/autonómica/cataluña/02_gestion_y_administracion_centros/D102_2010_autonomia_centros_educativos.md) (Autonomía de los centros educativos).
  * `03_ordenacion_curricular_y_ensenanzas`: [Ley 8/2022](file:///c:/Users/norbe/Documents/Normativa Actualizada 2026/open-lex-edu/autonómica/cataluña/03_ordenacion_curricular_y_ensenanzas/L8_2022_us_aprenentatge_llengues_oficials_ensenyament.md) (Uso y aprendizaje de las lenguas oficiales en la enseñanza no universitaria).
  * `05_alumnado_y_servicios_escolares`: [Decreto 11/2021](file:///c:/Users/norbe/Documents/Normativa Actualizada 2026/open-lex-edu/autonómica/cataluña/05_alumnado_y_servicios_escolares/D11_2021_programacion_oferta_educativa_procedimiento_admision.md) (Programación de la oferta educativa y del procedimiento de admisión).
  * `06_atencion_diversidad_y_orientacion`: [Decreto 150/2017](file:///c:/Users/norbe/Documents/Normativa Actualizada 2026/open-lex-edu/autonómica/cataluña/06_atencion_diversidad_y_orientacion/D150_2017_atencion_educativa_alumnado_sistema_inclusivo.md) (Atención educativa al alumnado en el marco de un sistema inclusivo).
  * `08_personal_docente`: [Decret 39/2014](file:///c:/Users/norbe/Documents/Normativa Actualizada 2026/open-lex-edu/autonómica/cataluña/08_personal_docente/D39_2014_perfil_provisio_llocs_treball_docents.md) (Regulació dels procediments per definir el perfil i la provisió dels llocs de treball docents).

* **País Vasco (BOPV / BOE)**:
  * `01_marco_normativo_general_y_organico`: [Ley 17/2023](file:///c:/Users/norbe/Documents/Normativa Actualizada 2026/open-lex-edu/autonómica/país_vasco/01_marco_normativo_general_y_organico/L17_2023_educacion_pais_vasco.md) (Ley de Educación del País Vasco).
  * `01_marco_normativo_general_y_organico`: [Decreto 381/2024](file:///c:/Users/norbe/Documents/Normativa Actualizada 2026/open-lex-edu/autonómica/país_vasco/01_marco_normativo_general_y_organico/D381_2024_estructura_organica_funcional_departamento_educacion.md) (Estructura orgánica y funcional del Departamento de Educación).
  * `02_gestion_y_administracion_centros`: [Ley 13/1988](file:///c:/Users/norbe/Documents/Normativa Actualizada 2026/open-lex-edu/autonómica/país_vasco/02_gestion_y_administracion_centros/L13_1988_consejos_escolares_euskadi.md) (Consejos Escolares de Euskadi).
  * `02_gestion_y_administracion_centros`: [Decreto 29/2023](file:///c:/Users/norbe/Documents/Normativa Actualizada 2026/open-lex-edu/autonómica/país_vasco/02_gestion_y_administracion_centros/D29_2023_acceso_ejercicio_reconocimiento_funcion_directiva.md) (Acceso, ejercicio y reconocimiento de la función directiva en centros docentes públicos).
  * `03_ordenacion_curricular_y_ensenanzas`: [Ley 10/1982](file:///c:/Users/norbe/Documents/Normativa Actualizada 2026/open-lex-edu/autonómica/país_vasco/03_ordenacion_curricular_y_ensenanzas/L10_1982_normalizacion_uso_euskera_ensenanza.md) (Básica de normalización del uso del Euskera - Ámbito de la enseñanza).
  * `04_organizacion_escolar_y_funcionamiento`: [Decreto 98/2016](file:///c:/Users/norbe/Documents/Normativa Actualizada 2026/open-lex-edu/autonómica/país_vasco/04_organizacion_escolar_y_funcionamiento/D98_2016_inspeccion_educacion_pais_vasco.md) (Inspección de Educación en la Comunidad Autónoma del País Vasco).
  * `05_alumnado_y_servicios_escolares`: [Decreto 1/2018](file:///c:/Users/norbe/Documents/Normativa Actualizada 2026/open-lex-edu/autonómica/país_vasco/05_alumnado_y_servicios_escolares/D1_2018_admision_escolarizacion_alumnado_centros_docentes.md) (Admisión y escolarización del alumnado en centros docentes públicos y concertados).
  * `06_atencion_diversidad_y_orientacion`: [Decreto 78/2024](file:///c:/Users/norbe/Documents/Normativa Actualizada 2026/open-lex-edu/autonómica/país_vasco/06_atencion_diversidad_y_orientacion/D78_2024_respuesta_diversidad_sistema_educativo_inclusivo.md) (Respuesta a la diversidad en el marco de un sistema educativo inclusivo).
  * `07_convivencia_bienestar_y_protocolos`: [Decreto 201/2008](file:///c:/Users/norbe/Documents/Normativa Actualizada 2026/open-lex-edu/autonómica/país_vasco/07_convivencia_bienestar_y_protocolos/D201_2008_derechos_deberes_alumnado_convivencia_centros.md) (Derechos y deberes de los alumnos y alumnas y normas de convivencia en centros docentes no universitarios).

* **Principado de Asturias (BOPA / BOE - Complemento Troncal)**:
  * `02_gestion_y_administracion_centros`: [Ley 9/1996](file:///c:/Users/norbe/Documents/Normativa Actualizada 2026/open-lex-edu/autonómica/asturias/02_gestion_y_administracion_centros/L9_1996_consejo_escolar_principado_asturias.md) (Consejo Escolar del Principado de Asturias).

* **Illes Balears (BOIB / BOE - Complemento Troncal)**:
  * `01_marco_normativo_general_y_organico`: [Ley 1/2022](file:///c:/Users/norbe/Documents/Normativa Actualizada 2026/open-lex-edu/autonómica/baleares/01_marco_normativo_general_y_organico/L1_2022_educacion_illes_balears.md) (Ley de Educación de las Illes Balears - LEIB).
  * `02_gestion_y_administracion_centros`: [Ley 9/1998](file:///c:/Users/norbe/Documents/Normativa Actualizada 2026/open-lex-edu/autonómica/baleares/02_gestion_y_administracion_centros/L9_1998_consejos_escolares_illes_balears.md) (Consejos Escolares de las Illes Balears).

## 📜 Disposiciones Autonómicas con Rango de Orden (Lote 1)

Incorporación y transcripción íntegra de las disposiciones sustantivas y de desarrollo reglamentario con rango de Orden de las Comunidades Autónomas (evaluación, admisión, organización de jornada, atención a la diversidad y convivencia escolar):

* **Aragón (BOA)**:
  * `04_organizacion_escolar_y_funcionamiento`: [Orden de 11 de noviembre de 2014](file:///c:/Users/norbe/Documents/Normativa Actualizada 2026/open-lex-edu/autonómica/aragón/04_organizacion_escolar_y_funcionamiento/O11_11_2014_regulacion_jornada_escolar_centros_infantil_primaria.md) (Regulación de la jornada escolar en centros de Educación Infantil y Primaria).
  * `05_alumnado_y_servicios_escolares`: [Orden ECD/214/2022](file:///c:/Users/norbe/Documents/Normativa Actualizada 2026/open-lex-edu/autonómica/aragón/05_alumnado_y_servicios_escolares/OECD214_2022_procedimiento_admision_escolarizacion_alumnado.md) (Procedimiento de admisión y escolarización de alumnado).
  * `06_atencion_diversidad_y_orientacion`: [Orden ECD/1005/2018](file:///c:/Users/norbe/Documents/Normativa Actualizada 2026/open-lex-edu/autonómica/aragón/06_atencion_diversidad_y_orientacion/OECD1005_2018_actuaciones_intervencion_educativa_inclusiva.md) (Actuaciones de intervención educativa inclusiva).
  * `07_convivencia_bienestar_y_protocolos`: [Orden ECD/559/2020](file:///c:/Users/norbe/Documents/Normativa Actualizada 2026/open-lex-edu/autonómica/aragón/07_convivencia_bienestar_y_protocolos/OECD559_2020_modelo_carta_derechos_deberes_normas_convivencia.md) (Modelo de carta de derechos y deberes y normas de convivencia escolar).

* **Cantabria (BOC)**:
  * `03_ordenacion_curricular_y_ensenanzas`: [Orden EDU/60/2022](file:///c:/Users/norbe/Documents/Normativa Actualizada 2026/open-lex-edu/autonómica/cantabria/03_ordenacion_curricular_y_ensenanzas/O60_2022_instrucciones_evaluacion_educacion_primaria.md) (Instrucciones de evaluación en Educación Primaria).
  * `03_ordenacion_curricular_y_ensenanzas`: [Orden EDU/65/2022](file:///c:/Users/norbe/Documents/Normativa Actualizada 2026/open-lex-edu/autonómica/cantabria/03_ordenacion_curricular_y_ensenanzas/O65_2022_instrucciones_evaluacion_secundaria_obligatoria_bachillerato.md) (Instrucciones de evaluación en Educación Secundaria Obligatoria y Bachillerato).
  * `04_organizacion_escolar_y_funcionamiento`: [Orden ECD/65/2014](file:///c:/Users/norbe/Documents/Normativa Actualizada 2026/open-lex-edu/autonómica/cantabria/04_organizacion_escolar_y_funcionamiento/O65_2014_condiciones_implantacion_jornada_continuada_centros_infantil_primaria.md) (Condiciones e implantación de la jornada continuada en centros de Infantil y Primaria).
  * `05_alumnado_y_servicios_escolares`: [Orden EDU/5/2022](file:///c:/Users/norbe/Documents/Normativa Actualizada 2026/open-lex-edu/autonómica/cantabria/05_alumnado_y_servicios_escolares/O5_2022_procedimiento_admision_alumnado_centros_docentes.md) (Procedimiento de admisión del alumnado en centros docentes sostenidos con fondos públicos).

* **Principado de Asturias (BOPA)**:
  * `03_ordenacion_curricular_y_ensenanzas`: [Resolución de 12 de julio de 2022](file:///c:/Users/norbe/Documents/Normativa Actualizada 2026/open-lex-edu/autonómica/asturias/03_ordenacion_curricular_y_ensenanzas/O12_7_2022_regulacion_evaluacion_aprendizaje_educacion_primaria.md) (Regulación de la evaluación del aprendizaje en Educación Primaria).
  * `03_ordenacion_curricular_y_ensenanzas`: [Resolución de 29 de julio de 2022 (ESO)](file:///c:/Users/norbe/Documents/Normativa Actualizada 2026/open-lex-edu/autonómica/asturias/03_ordenacion_curricular_y_ensenanzas/O29_7_2022_regulacion_evaluacion_aprendizaje_secundaria_obligatoria.md) (Regulación de la evaluación del aprendizaje en Educación Secundaria Obligatoria).
  * `03_ordenacion_curricular_y_ensenanzas`: [Resolución de 29 de julio de 2022 (Bachillerato)](file:///c:/Users/norbe/Documents/Normativa Actualizada 2026/open-lex-edu/autonómica/asturias/03_ordenacion_curricular_y_ensenanzas/O29_7_2022_regulacion_evaluacion_aprendizaje_bachillerato.md) (Regulación de la evaluación del aprendizaje en Bachillerato).
  * `04_organizacion_escolar_y_funcionamiento`: [Resolución de 18 de junio de 2009](file:///c:/Users/norbe/Documents/Normativa Actualizada 2026/open-lex-edu/autonómica/asturias/04_organizacion_escolar_y_funcionamiento/O18_6_2009_instrucciones_organizacion_funcionamiento_colegios_infantil_primaria.md) (Instrucciones para la organización y funcionamiento de colegios de Infantil y Primaria).
  * `05_alumnado_y_servicios_escolares`: [Resolución de 22 de marzo de 2021](file:///c:/Users/norbe/Documents/Normativa Actualizada 2026/open-lex-edu/autonómica/asturias/05_alumnado_y_servicios_escolares/O22_3_2021_procedimiento_admision_alumnado_centros_docentes.md) (Procedimiento de admisión del alumnado en centros docentes).

* **Illes Balears (BOIB)**:
  * `03_ordenacion_curricular_y_ensenanzas`: [Orden de 12 de julio de 2022](file:///c:/Users/norbe/Documents/Normativa Actualizada 2026/open-lex-edu/autonómica/baleares/03_ordenacion_curricular_y_ensenanzas/O12_7_2022_regulacion_evaluacion_educacion_primaria.md) (Regulación de la evaluación en Educación Primaria).
  * `03_ordenacion_curricular_y_ensenanzas`: [Orden de 26 de octubre de 2022](file:///c:/Users/norbe/Documents/Normativa Actualizada 2026/open-lex-edu/autonómica/baleares/03_ordenacion_curricular_y_ensenanzas/O26_10_2022_regulacion_evaluacion_secundaria_obligatoria.md) (Regulación de la evaluación en Educación Secundaria Obligatoria).
  * `03_ordenacion_curricular_y_ensenanzas`: [Orden de 27 de octubre de 2022](file:///c:/Users/norbe/Documents/Normativa Actualizada 2026/open-lex-edu/autonómica/baleares/03_ordenacion_curricular_y_ensenanzas/O27_10_2022_regulacion_evaluacion_bachillerato.md) (Regulación de la evaluación en Bachillerato).
  * `05_alumnado_y_servicios_escolares`: [Orden de 14 de febrero de 2023](file:///c:/Users/norbe/Documents/Normativa Actualizada 2026/open-lex-edu/autonómica/baleares/05_alumnado_y_servicios_escolares/O14_2_2023_desarrollo_regimen_admision_alumnos_centros_sostenidos_fondos_publicos.md) (Desarrollo del régimen de admisión de alumnos en centros sostenidos con fondos públicos).
  * `06_atencion_diversidad_y_orientacion`: [Orden de 22 de mayo de 2019](file:///c:/Users/norbe/Documents/Normativa Actualizada 2026/open-lex-edu/autonómica/baleares/06_atencion_diversidad_y_orientacion/O22_5_2019_medidas_atencion_diversidad_centros_educativos.md) (Medidas de atención a la diversidad en centros educativos).

## 📜 Disposiciones Autonómicas con Rango de Orden (Lote 2)

Incorporación y transcripción íntegra de las disposiciones sustantivas y de desarrollo reglamentario con rango de Orden del segundo bloque de Comunidades Autónomas (evaluación, admisión, organización horaria y atención a la diversidad e inclusión):

* **Castilla-La Mancha (DOCM)**:
  * `03_ordenacion_curricular_y_ensenanzas`: [Orden 185/2022](file:///c:/Users/norbe/Documents/Normativa Actualizada 2026/open-lex-edu/autonómica/castilla_la_mancha/03_ordenacion_curricular_y_ensenanzas/O185_2022_regulacion_evaluacion_educacion_primaria.md) (Regulación de la evaluación en la etapa de Educación Primaria).
  * `03_ordenacion_curricular_y_ensenanzas`: [Orden 186/2022](file:///c:/Users/norbe/Documents/Normativa Actualizada 2026/open-lex-edu/autonómica/castilla_la_mancha/03_ordenacion_curricular_y_ensenanzas/O186_2022_regulacion_evaluacion_secundaria_obligatoria.md) (Regulación de la evaluación en la etapa de Educación Secundaria Obligatoria).
  * `03_ordenacion_curricular_y_ensenanzas`: [Orden 187/2022](file:///c:/Users/norbe/Documents/Normativa Actualizada 2026/open-lex-edu/autonómica/castilla_la_mancha/03_ordenacion_curricular_y_ensenanzas/O187_2022_regulacion_evaluacion_bachillerato.md) (Regulación de la evaluación en la etapa de Bachillerato).
  * `05_alumnado_y_servicios_escolares`: [Orden 12/2022](file:///c:/Users/norbe/Documents/Normativa Actualizada 2026/open-lex-edu/autonómica/castilla_la_mancha/05_alumnado_y_servicios_escolares/O12_2022_desarrollo_proceso_admision_alumnado_centros_docentes.md) (Desarrollo del proceso de admisión del alumnado en centros docentes sostenidos con fondos públicos).

* **Castilla y León (BOCYL)**:
  * `03_ordenacion_curricular_y_ensenanzas`: [Orden EDU/423/2024](file:///c:/Users/norbe/Documents/Normativa Actualizada 2026/open-lex-edu/autonómica/castilla_y_león/03_ordenacion_curricular_y_ensenanzas/O423_2024_desarrollo_evaluacion_promocion_educacion_primaria.md) (Desarrollo de la evaluación y promoción en Educación Primaria).
  * `03_ordenacion_curricular_y_ensenanzas`: [Orden EDU/424/2024](file:///c:/Users/norbe/Documents/Normativa Actualizada 2026/open-lex-edu/autonómica/castilla_y_león/03_ordenacion_curricular_y_ensenanzas/O424_2024_desarrollo_evaluacion_promocion_titulacion_secundaria_obligatoria.md) (Desarrollo de la evaluación, promoción y titulación en Educación Secundaria Obligatoria).
  * `03_ordenacion_curricular_y_ensenanzas`: [Orden EDU/425/2024](file:///c:/Users/norbe/Documents/Normativa Actualizada 2026/open-lex-edu/autonómica/castilla_y_león/03_ordenacion_curricular_y_ensenanzas/O425_2024_desarrollo_evaluacion_promocion_titulacion_bachillerato.md) (Desarrollo de la evaluación, promoción y titulación en Bachillerato).
  * `05_alumnado_y_servicios_escolares`: [Orden EDU/70/2019](file:///c:/Users/norbe/Documents/Normativa Actualizada 2026/open-lex-edu/autonómica/castilla_y_león/05_alumnado_y_servicios_escolares/O70_2019_desarrollo_reglamentario_admision_alumnado_centros_docentes.md) (Desarrollo reglamentario de la admisión del alumnado en centros docentes sostenidos con fondos públicos).

* **Extremadura (DOE)**:
  * `03_ordenacion_curricular_y_ensenanzas`: [Orden de 9 de diciembre de 2022](file:///c:/Users/norbe/Documents/Normativa Actualizada 2026/open-lex-edu/autonómica/extremadura/03_ordenacion_curricular_y_ensenanzas/O9_12_2022_regulacion_evaluacion_infantil_primaria_eso_bachillerato.md) (Regulación de la evaluación del alumnado en Educación Infantil, Primaria, ESO y Bachillerato).
  * `04_organizacion_escolar_y_funcionamiento`: [Orden de 17 de junio de 2011](file:///c:/Users/norbe/Documents/Normativa Actualizada 2026/open-lex-edu/autonómica/extremadura/04_organizacion_escolar_y_funcionamiento/O17_6_2011_regulacion_horarios_centros_jornada_escolar.md) (Regulación de los horarios de los centros y jornada escolar en Infantil y Primaria).
  * `05_alumnado_y_servicios_escolares`: [Orden de 3 de enero de 2022](file:///c:/Users/norbe/Documents/Normativa Actualizada 2026/open-lex-edu/autonómica/extremadura/05_alumnado_y_servicios_escolares/O3_1_2022_regulacion_procedimiento_admision_alumnado_centros_docentes.md) (Procedimiento de admisión del alumnado en centros docentes sostenidos con fondos públicos).
  * `06_atencion_diversidad_y_orientacion`: [Orden de 27 de febrero de 2019](file:///c:/Users/norbe/Documents/Normativa Actualizada 2026/open-lex-edu/autonómica/extremadura/06_atencion_diversidad_y_orientacion/O27_2_2019_organizacion_respuesta_educativa_inclusion_alumnado.md) (Organización de la respuesta educativa para la inclusión del alumnado).

* **Galicia (DOG)**:
  * `03_ordenacion_curricular_y_ensenanzas`: [Orde do 26 de maio de 2023 (Primaria)](file:///c:/Users/norbe/Documents/Normativa Actualizada 2026/open-lex-edu/autonómica/galicia/03_ordenacion_curricular_y_ensenanzas/O26_5_2023_desenvolvemento_curriculo_regulacion_avaliacion_educacion_primaria.md) (Desenvolvemento do currículo e regulación da avaliación en Educación Primaria).
  * `03_ordenacion_curricular_y_ensenanzas`: [Orde do 26 de maio de 2023 (ESO)](file:///c:/Users/norbe/Documents/Normativa Actualizada 2026/open-lex-edu/autonómica/galicia/03_ordenacion_curricular_y_ensenanzas/O26_5_2023_desenvolvemento_curriculo_regulacion_avaliacion_secundaria_obrigatoria.md) (Desenvolvemento do currículo e regulación da avaliación en Educación Secundaria Obrigatoria).
  * `03_ordenacion_curricular_y_ensenanzas`: [Orde do 26 de maio de 2023 (Bacharelato)](file:///c:/Users/norbe/Documents/Normativa Actualizada 2026/open-lex-edu/autonómica/galicia/03_ordenacion_curricular_y_ensenanzas/O26_5_2023_desenvolvemento_curriculo_regulacion_avaliacion_bacharelato.md) (Desenvolvemento do currículo e regulación da avaliación en Bacharelato).
  * `05_alumnado_y_servicios_escolares`: [Orde do 21 de outubro de 2022](file:///c:/Users/norbe/Documents/Normativa Actualizada 2026/open-lex-edu/autonómica/galicia/05_alumnado_y_servicios_escolares/O21_10_2022_procedemento_admision_alumnado_centros_docentes.md) (Procedemento para a admisión do alumnado en centros docentes sostidos con fondos públicos).

## 📜 Disposiciones Autonómicas con Rango de Orden (Lote 3)

Incorporación y transcripción íntegra de las disposiciones sustantivas y de desarrollo reglamentario con rango de Orden del tercer bloque de Comunidades Autónomas (evaluación, admisión, organización horaria y atención a la diversidad e inclusión):

* **Comunitat Valenciana (DOGV)**:
  * `04_organizacion_escolar_y_funcionamiento`: [Orden 9/2022](file:///c:/Users/norbe/Documents/Normativa Actualizada 2026/open-lex-edu/autonómica/valencia/04_organizacion_escolar_y_funcionamiento/O9_2022_regulacion_procedimiento_modificacion_jornada_escolar.md) (Regulación y condiciones del procedimiento para solicitar la modificación de la jornada escolar).
  * `05_alumnado_y_servicios_escolares`: [Orden 8/2024](file:///c:/Users/norbe/Documents/Normativa Actualizada 2026/open-lex-edu/autonómica/valencia/05_alumnado_y_servicios_escolares/O8_2024_regulacion_procedimiento_admision_alumnado_centros_docentes.md) (Regulación del procedimiento de admisión del alumnado en centros docentes sostenidos con fondos públicos).
  * `06_atencion_diversidad_y_orientacion`: [Orden 20/2019](file:///c:/Users/norbe/Documents/Normativa Actualizada 2026/open-lex-edu/autonómica/valencia/06_atencion_diversidad_y_orientacion/O20_2019_organizacion_respuesta_educativa_inclusion_alumnado.md) (Organización de la respuesta educativa para la inclusión del alumnado).
  * `06_atencion_diversidad_y_orientacion`: [Orden 10/2023](file:///c:/Users/norbe/Documents/Normativa Actualizada 2026/open-lex-edu/autonómica/valencia/06_atencion_diversidad_y_orientacion/O10_2023_organizacion_funcionamiento_orientacion_educativa_profesional.md) (Organización y funcionamiento de la orientación educativa y profesional en el sistema educativo valenciano).

* **Región de Murcia (BORM)**:
  * `03_ordenacion_curricular_y_ensenanzas`: [Orden de 20 de noviembre de 2014](file:///c:/Users/norbe/Documents/Normativa Actualizada 2026/open-lex-edu/autonómica/murcia/03_ordenacion_curricular_y_ensenanzas/O20_11_2014_organizacion_evaluacion_educacion_primaria.md) (Organización y evaluación en la etapa de Educación Primaria).
  * `03_ordenacion_curricular_y_ensenanzas`: [Orden de 5 de mayo de 2016](file:///c:/Users/norbe/Documents/Normativa Actualizada 2026/open-lex-edu/autonómica/murcia/03_ordenacion_curricular_y_ensenanzas/O5_5_2016_regulacion_procesos_evaluacion_secundaria_bachillerato.md) (Regulación de los procesos de evaluación en Educación Secundaria Obligatoria y Bachillerato).
  * `04_organizacion_escolar_y_funcionamiento`: [Orden de 15 de febrero de 2023](file:///c:/Users/norbe/Documents/Normativa Actualizada 2026/open-lex-edu/autonómica/murcia/04_organizacion_escolar_y_funcionamiento/O15_2_2023_regulacion_calendario_horario_jornada_escolar.md) (Regulación del calendario, horario y jornada escolar en centros sostenidos con fondos públicos).
  * `06_atencion_diversidad_y_orientacion`: [Orden de 4 de junio de 2010](file:///c:/Users/norbe/Documents/Normativa Actualizada 2026/open-lex-edu/autonómica/murcia/06_atencion_diversidad_y_orientacion/O4_6_2010_regulacion_plan_atencion_diversidad_centros_docentes.md) (Regulación del Plan de Atención a la Diversidad en centros docentes sostenidos con fondos públicos).

* **Comunidad Foral de Navarra (BON / LexNavarra)**:
  * `03_ordenacion_curricular_y_ensenanzas`: [Orden Foral 52/2023](file:///c:/Users/norbe/Documents/Normativa Actualizada 2026/open-lex-edu/autonómica/navarra/03_ordenacion_curricular_y_ensenanzas/OF52_2023_regulacion_evaluacion_promocion_educacion_primaria.md) (Regulación de la evaluación y promoción del alumnado de Educación Primaria).
  * `03_ordenacion_curricular_y_ensenanzas`: [Orden Foral 53/2023](file:///c:/Users/norbe/Documents/Normativa Actualizada 2026/open-lex-edu/autonómica/navarra/03_ordenacion_curricular_y_ensenanzas/OF53_2023_regulacion_evaluacion_promocion_titulacion_secundaria_obligatoria.md) (Regulación de la evaluación, promoción y titulación del alumnado de ESO).
  * `03_ordenacion_curricular_y_ensenanzas`: [Orden Foral 45/2023](file:///c:/Users/norbe/Documents/Normativa Actualizada 2026/open-lex-edu/autonómica/navarra/03_ordenacion_curricular_y_ensenanzas/OF45_2023_regulacion_evaluacion_promocion_titulacion_bachillerato.md) (Regulación de la evaluación, promoción y titulación del alumnado de Bachillerato).
  * `05_alumnado_y_servicios_escolares`: [Orden Foral 46/2021](file:///c:/Users/norbe/Documents/Normativa Actualizada 2026/open-lex-edu/autonómica/navarra/05_alumnado_y_servicios_escolares/OF46_2021_desarrollo_proceso_admision_alumnado_centros_docentes.md) (Desarrollo del proceso de admisión del alumnado en centros públicos y privados concertados).

* **La Rioja (BOR)**:
  * `04_organizacion_escolar_y_funcionamiento`: [Orden de 18 de febrero de 2011](file:///c:/Users/norbe/Documents/Normativa Actualizada 2026/open-lex-edu/autonómica/la_rioja/04_organizacion_escolar_y_funcionamiento/O18_2_2011_procedimiento_modificacion_jornada_escolar.md) (Procedimiento para la modificación de la jornada escolar en centros de Infantil y Primaria).
  * `05_alumnado_y_servicios_escolares`: [Orden EDC/20/2021](file:///c:/Users/norbe/Documents/Normativa Actualizada 2026/open-lex-edu/autonómica/la_rioja/05_alumnado_y_servicios_escolares/OEDC20_2021_regulacion_procedimiento_admision_alumnado_centros_docentes.md) (Regulación del procedimiento de admisión del alumnado en centros docentes sostenidos con fondos públicos).
  * `06_atencion_diversidad_y_orientacion`: [Orden EDE/75/2025](file:///c:/Users/norbe/Documents/Normativa Actualizada 2026/open-lex-edu/autonómica/la_rioja/06_atencion_diversidad_y_orientacion/OEDE75_2025_regulacion_plan_atencion_diferencias_individuales.md) (Regulación del Plan de Atención a las Diferencias Individuales en centros docentes).
  * `06_atencion_diversidad_y_orientacion`: [Orden EDU/53/2018](file:///c:/Users/norbe/Documents/Normativa Actualizada 2026/open-lex-edu/autonómica/la_rioja/06_atencion_diversidad_y_orientacion/OEDU53_2018_regulacion_evaluacion_psicopedagogica_centros_docentes.md) (Regulación de la evaluación psicopedagógica en centros docentes).

## 📜 Disposiciones Autonómicas con Rango de Orden (Lote 4)

Incorporación y transcripción íntegra de las disposiciones sustantivas y de desarrollo reglamentario con rango de Orden del cuarto bloque de Comunidades Autónomas, completando la cobertura simétrica nacional (evaluación, jornada escolar, admisión, inclusión y convivencia):

* **Cataluña (DOGC)**:
  * `03_ordenacion_curricular_y_ensenanzas`: [Ordre ENS/164/2016](file:///c:/Users/norbe/Documents/Normativa Actualizada 2026/open-lex-edu/autonómica/cataluña/03_ordenacion_curricular_y_ensenanzas/O164_2016_procediment_documents_avaluacio_educacio_primaria.md) (Procediment, documents i requisits formals del procés d'avaluació en l'educació primària).
  * `03_ordenacion_curricular_y_ensenanzas`: [Ordre ENS/108/2018](file:///c:/Users/norbe/Documents/Normativa Actualizada 2026/open-lex-edu/autonómica/cataluña/03_ordenacion_curricular_y_ensenanzas/O108_2018_procediment_documents_avaluacio_secundaria_obligatoria.md) (Procediment, documents i requisits formals del procés d'avaluació a l'educació secundària obligatòria).
  * `03_ordenacion_curricular_y_ensenanzas`: [Ordre ENS/217/2017](file:///c:/Users/norbe/Documents/Normativa Actualizada 2026/open-lex-edu/autonómica/cataluña/03_ordenacion_curricular_y_ensenanzas/O217_2017_procediment_documents_avaluacio_batxillerat.md) (Procediment, documents i requisits formals del procés d'avaluació al batxillerat).
  * `04_organizacion_escolar_y_funcionamiento`: [Ordre EDU/113/2022](file:///c:/Users/norbe/Documents/Normativa Actualizada 2026/open-lex-edu/autonómica/cataluña/04_organizacion_escolar_y_funcionamiento/O113_2022_calendari_escolar_horari_jornada_centres_educatius.md) (Calendari escolar, condicions de l'horari escolar i jornada continuada).
  * `06_atencion_diversidad_y_orientacion`: [Ordre ENS/274/2012](file:///c:/Users/norbe/Documents/Normativa Actualizada 2026/open-lex-edu/autonómica/cataluña/06_atencion_diversidad_y_orientacion/O274_2012_atencio_educativa_alumnat_necessitats_especifiques_suport.md) (Atenció educativa a l'alumnat amb necessitats específiques de suport educatiu i serveis de suport a la inclusió).
  * `07_convivencia_bienestar_y_protocolos`: [Ordre EDU/8/2023](file:///c:/Users/norbe/Documents/Normativa Actualizada 2026/open-lex-edu/autonómica/cataluña/07_convivencia_bienestar_y_protocolos/O8_2023_carta_compromis_educatiu_convivencia_escolar.md) (Carta de compromís educatiu i directrius per a la convivència escolar).

* **País Vasco (BOPV)**:
  * `03_ordenacion_curricular_y_ensenanzas`: [Orden de 22 de enero de 2024](file:///c:/Users/norbe/Documents/Normativa Actualizada 2026/open-lex-edu/autonómica/país_vasco/03_ordenacion_curricular_y_ensenanzas/O22_1_2024_regulacion_evaluacion_infantil_basica_bachillerato.md) (Regulación de la evaluación en Infantil, y evaluación, promoción y titulación en Básica y Bachillerato).
  * `04_organizacion_escolar_y_funcionamiento`: [Orden de 23 de julio de 2008](file:///c:/Users/norbe/Documents/Normativa Actualizada 2026/open-lex-edu/autonómica/país_vasco/04_organizacion_escolar_y_funcionamiento/O23_7_2008_jornada_horario_escolar_centros_infantil_primaria.md) (Regulación de la jornada y el horario escolar en centros docentes públicos de Educación Infantil y Primaria).
  * `04_organizacion_escolar_y_funcionamiento`: [Orden de 31 de mayo de 2024](file:///c:/Users/norbe/Documents/Normativa Actualizada 2026/open-lex-edu/autonómica/país_vasco/04_organizacion_escolar_y_funcionamiento/O31_5_2024_aprobacion_calendario_escolar_centros_no_universitarios.md) (Aprobación del calendario escolar para centros docentes no universitarios).
  * `05_alumnado_y_servicios_escolares`: [Orden de 17 de enero de 2023](file:///c:/Users/norbe/Documents/Normativa Actualizada 2026/open-lex-edu/autonómica/país_vasco/05_alumnado_y_servicios_escolares/O17_1_2023_procedimiento_admision_alumnado_centros_docentes.md) (Procedimiento de admisión, baremación y calendario de escolarización en centros públicos y concertados).
  * `06_atencion_diversidad_y_orientacion`: [Orden de 24 de julio de 1998](file:///c:/Users/norbe/Documents/Normativa Actualizada 2026/open-lex-edu/autonómica/país_vasco/06_atencion_diversidad_y_orientacion/O24_7_1998_planes_atencion_diversidad_necesidades_educativas_especiales.md) (Regulación de los planes de atención a la diversidad y necesidades educativas especiales).
  * `08_personal_docente`: [Orden de 4 de julio de 2018](file:///c:/Users/norbe/Documents/Normativa Actualizada 2026/open-lex-edu/autonómica/país_vasco/08_personal_docente/O4_7_2018_gestion_listas_candidatos_sustituciones_docentes.md) (Gestión de las listas de candidatos/as a la cobertura de necesidades temporales de personal docente).

* **Cantabria (BOC - Complemento Troncal)**:
  * `03_ordenacion_curricular_y_ensenanzas`: [Orden EDU/68/2022](file:///c:/Users/norbe/Documents/Normativa Actualizada 2026/open-lex-edu/autonómica/cantabria/03_ordenacion_curricular_y_ensenanzas/O68_2022_instrucciones_implantacion_evaluacion_bachillerato.md) (Instrucciones para la implantación y evaluación en Bachillerato).
  * `04_organizacion_escolar_y_funcionamiento`: [Orden EDU/19/2021](file:///c:/Users/norbe/Documents/Normativa Actualizada 2026/open-lex-edu/autonómica/cantabria/04_organizacion_escolar_y_funcionamiento/O19_2021_horarios_calendario_organizacion_centros_publicos.md) (Regulación de los horarios, calendario y aspectos organizativos generales de centros públicos).
  * `06_atencion_diversidad_y_orientacion`: [Orden EDU/21/2019](file:///c:/Users/norbe/Documents/Normativa Actualizada 2026/open-lex-edu/autonómica/cantabria/06_atencion_diversidad_y_orientacion/O21_2019_organizacion_respuesta_educativa_diversidad_inclusion.md) (Organización de la respuesta educativa a la diversidad del alumnado).
  * `07_convivencia_bienestar_y_protocolos`: [Orden EDU/61/2022](file:///c:/Users/norbe/Documents/Normativa Actualizada 2026/open-lex-edu/autonómica/cantabria/07_convivencia_bienestar_y_protocolos/O61_2022_convivencia_escolar_protocolos_bienestar_infantil.md) (Marco de convivencia escolar y protocolos de bienestar infantil - LOPIVI).

## 📋 Disposiciones e Instrucciones Autonómicas con Rango de Resolución (Lote 1)

Incorporación y transcripción íntegra de las resoluciones sustantivas y de gestión operativa del primer bloque de Comunidades Autónomas (instrucciones de inicio de curso, calendarios escolares, planes de actuación de la Inspección de Educación, coordinación de bienestar y protección del menor - LOPIVI, y regulación de la fase de prácticas docentes):

* **Aragón (BOA / EducaAragón)**:
  * `04_organizacion_escolar_y_funcionamiento`: [Resolución de 29 de abril de 2025](file:///c:/Users/norbe/Documents/Normativa Actualizada 2026/open-lex-edu/autonómica/aragón/04_organizacion_escolar_y_funcionamiento/R29_4_2025_calendario_escolar_instrucciones_curso_aragon.md) (Calendario escolar e instrucciones complementarias de curso).
  * `04_organizacion_escolar_y_funcionamiento`: [Resolución de 30 de octubre de 2025](file:///c:/Users/norbe/Documents/Normativa Actualizada 2026/open-lex-edu/autonómica/aragón/04_organizacion_escolar_y_funcionamiento/R30_10_2025_plan_general_actuacion_inspeccion_educacion_aragon.md) (Plan General de Actuación de la Inspección de Educación 2025-2028).
  * `07_convivencia_bienestar_y_protocolos`: [Resolución de 1 de septiembre de 2025](file:///c:/Users/norbe/Documents/Normativa Actualizada 2026/open-lex-edu/autonómica/aragón/07_convivencia_bienestar_y_protocolos/R1_9_2025_instrucciones_coordinador_bienestar_proteccion_alumnado_aragon.md) (Instrucciones sobre la figura del Coordinador/a de Bienestar y Protección - LOPIVI).
  * `08_personal_docente`: [Resolución de 7 de agosto de 2026](file:///c:/Users/norbe/Documents/Normativa Actualizada 2026/open-lex-edu/autonómica/aragón/08_personal_docente/R7_8_2026_regulacion_fase_practicas_cuerpos_docentes_aragon.md) (Regulación de la fase de prácticas de los aspirantes a cuerpos docentes).

* **Principado de Asturias (BOPA / Educastur)**:
  * `04_organizacion_escolar_y_funcionamiento`: [Resolución de 1 de junio de 2026](file:///c:/Users/norbe/Documents/Normativa Actualizada 2026/open-lex-edu/autonómica/asturias/04_organizacion_escolar_y_funcionamiento/R1_6_2026_calendario_escolar_instrucciones_curso_asturias.md) (Calendario escolar e instrucciones de organización del curso).
  * `04_organizacion_escolar_y_funcionamiento`: [Resolución de 7 de enero de 2026](file:///c:/Users/norbe/Documents/Normativa Actualizada 2026/open-lex-edu/autonómica/asturias/04_organizacion_escolar_y_funcionamiento/R7_1_2026_plan_actuacion_inspeccion_educativa_asturias.md) (Plan de Actuación del Servicio de Inspección Educativa 2025-2027).
  * `07_convivencia_bienestar_y_protocolos`: [Resolución de 1 de septiembre de 2025](file:///c:/Users/norbe/Documents/Normativa Actualizada 2026/open-lex-edu/autonómica/asturias/07_convivencia_bienestar_y_protocolos/R1_9_2025_instrucciones_coordinacion_bienestar_proteccion_alumnado_asturias.md) (Instrucciones sobre la coordinación de bienestar y protección del menor - LOPIVI).
  * `08_personal_docente`: [Resolución de 4 de septiembre de 2026](file:///c:/Users/norbe/Documents/Normativa Actualizada 2026/open-lex-edu/autonómica/asturias/08_personal_docente/R4_9_2026_regulacion_fase_practicas_cuerpos_docentes_asturias.md) (Regulación de la fase de prácticas de los aspirantes a cuerpos docentes).

* **Illes Balears (BOIB / CAIB)**:
  * `04_organizacion_escolar_y_funcionamiento`: [Resolució de 28 d'abril de 2025](file:///c:/Users/norbe/Documents/Normativa Actualizada 2026/open-lex-edu/autonómica/baleares/04_organizacion_escolar_y_funcionamiento/R28_4_2025_calendari_escolar_directrius_inici_curs_balears.md) (Calendari escolar i directrius d'inici de curs).
  * `04_organizacion_escolar_y_funcionamiento`: [Resolució de 15 de desembre de 2023](file:///c:/Users/norbe/Documents/Normativa Actualizada 2026/open-lex-edu/autonómica/baleares/04_organizacion_escolar_y_funcionamiento/R15_12_2023_pla_actuacio_inspeccio_educativa_balears.md) (Pla d'Actuació del Departament d'Inspecció Educativa 2024-2028).
  * `07_convivencia_bienestar_y_protocolos`: [Resolució de 24 de maig de 2023](file:///c:/Users/norbe/Documents/Normativa Actualizada 2026/open-lex-edu/autonómica/baleares/07_convivencia_bienestar_y_protocolos/R24_5_2023_coordinacio_benestar_proteccio_alumnat_balears.md) (Coordinació de benestar i protecció de l'alumnat - LOPIVI).
  * `08_personal_docente`: [Resolució de 2 de setembre de 2026](file:///c:/Users/norbe/Documents/Normativa Actualizada 2026/open-lex-edu/autonómica/baleares/08_personal_docente/R2_9_2026_regulacio_fase_practiques_cossos_docents_balears.md) (Regulació de la fase de pràctiques dels aspirants a cossos docents).

* **Cantabria (BOC / Educantabria)**:
  * `04_organizacion_escolar_y_funcionamiento`: [Resolución de 20 de marzo de 2025](file:///c:/Users/norbe/Documents/Normativa Actualizada 2026/open-lex-edu/autonómica/cantabria/04_organizacion_escolar_y_funcionamiento/R20_3_2025_calendario_escolar_instrucciones_organizacion_cantabria.md) (Calendario escolar e instrucciones de organización y funcionamiento).
  * `04_organizacion_escolar_y_funcionamiento`: [Resolución de 29 de noviembre de 2021](file:///c:/Users/norbe/Documents/Normativa Actualizada 2026/open-lex-edu/autonómica/cantabria/04_organizacion_escolar_y_funcionamiento/R29_11_2021_plan_actuacion_servicio_inspeccion_educacion_cantabria.md) (Plan de Actuación del Servicio de Inspección de Educación).
  * `07_convivencia_bienestar_y_protocolos`: [Resolución de 1 de septiembre de 2025](file:///c:/Users/norbe/Documents/Normativa Actualizada 2026/open-lex-edu/autonómica/cantabria/07_convivencia_bienestar_y_protocolos/R1_9_2025_instrucciones_coordinacion_bienestar_proteccion_alumnado_cantabria.md) (Instrucciones sobre la figura del coordinador/a de bienestar y protección - LOPIVI).
  * `08_personal_docente`: [Resolución de 17 de septiembre de 2026](file:///c:/Users/norbe/Documents/Normativa Actualizada 2026/open-lex-edu/autonómica/cantabria/08_personal_docente/R17_9_2026_regulacion_fase_practicas_cuerpos_docentes_cantabria.md) (Regulación de la fase de prácticas de los aspirantes a cuerpos docentes).

## 📋 Disposiciones e Instrucciones Autonómicas con Rango de Resolución (Lote 2)

Incorporación y transcripción íntegra de las resoluciones sustantivas y de gestión operativa del segundo bloque de Comunidades Autónomas (instrucciones de inicio de curso, calendarios escolares, planes de actuación de la Inspección de Educación, coordinación de bienestar y protección del menor - LOPIVI, y regulación de la fase de prácticas docentes):

* **Castilla-La Mancha (DOCM / EducaJCCM)**:
  * `04_organizacion_escolar_y_funcionamiento`: [Resolución de 1 de septiembre de 2025](file:///c:/Users/norbe/Documents/Normativa Actualizada 2026/open-lex-edu/autonómica/castilla_la_mancha/04_organizacion_escolar_y_funcionamiento/R1_9_2025_instrucciones_organizacion_funcionamiento_centros_castilla_la_mancha.md) (Instrucciones de organización y funcionamiento de centros docentes públicos).
  * `04_organizacion_escolar_y_funcionamiento`: [Resolución de 16 de julio de 2024](file:///c:/Users/norbe/Documents/Normativa Actualizada 2026/open-lex-edu/autonómica/castilla_la_mancha/04_organizacion_escolar_y_funcionamiento/R16_7_2024_plan_general_actuacion_formacion_inspeccion_castilla_la_mancha.md) (Plan General de Actuación y Formación de la Inspección de Educación).
  * `07_convivencia_bienestar_y_protocolos`: [Resolución de 1 de septiembre de 2025](file:///c:/Users/norbe/Documents/Normativa Actualizada 2026/open-lex-edu/autonómica/castilla_la_mancha/07_convivencia_bienestar_y_protocolos/R1_9_2025_instrucciones_coordinacion_bienestar_proteccion_menor_castilla_la_mancha.md) (Instrucciones sobre la coordinación de bienestar y protección del menor - LOPIVI).
  * `08_personal_docente`: [Resolución de 27 de agosto de 2026](file:///c:/Users/norbe/Documents/Normativa Actualizada 2026/open-lex-edu/autonómica/castilla_la_mancha/08_personal_docente/R27_8_2026_regulacion_fase_practicas_cuerpos_docentes_castilla_la_mancha.md) (Regulación de la fase de prácticas de los aspirantes a cuerpos docentes).

* **Castilla y León (BOCYL / EducaJCyL)**:
  * `04_organizacion_escolar_y_funcionamiento`: [Resolución de 28 de mayo de 2025](file:///c:/Users/norbe/Documents/Normativa Actualizada 2026/open-lex-edu/autonómica/castilla_y_león/04_organizacion_escolar_y_funcionamiento/R28_5_2025_instrucciones_organizacion_funcionamiento_centros_castilla_leon.md) (Instrucciones de organización y funcionamiento de centros públicos).
  * `04_organizacion_escolar_y_funcionamiento`: [Resolución de 18 de septiembre de 2025](file:///c:/Users/norbe/Documents/Normativa Actualizada 2026/open-lex-edu/autonómica/castilla_y_león/04_organizacion_escolar_y_funcionamiento/R18_9_2025_directrices_planes_actividades_inspeccion_castilla_leon.md) (Directrices para la elaboración de los planes de actividades de la Inspección de Educación).
  * `07_convivencia_bienestar_y_protocolos`: [Resolución de 1 de septiembre de 2025](file:///c:/Users/norbe/Documents/Normativa Actualizada 2026/open-lex-edu/autonómica/castilla_y_león/07_convivencia_bienestar_y_protocolos/R1_9_2025_instrucciones_coordinacion_bienestar_proteccion_alumnado_castilla_leon.md) (Instrucciones sobre la coordinación de bienestar y protección del alumnado - LOPIVI).
  * `08_personal_docente`: [Resolución de 28 de julio de 2026](file:///c:/Users/norbe/Documents/Normativa Actualizada 2026/open-lex-edu/autonómica/castilla_y_león/08_personal_docente/R28_7_2026_regulacion_fase_practicas_cuerpos_docentes_castilla_leon.md) (Regulación de la fase de prácticas de los aspirantes a cuerpos docentes).

* **Extremadura (DOE / Educarex)**:
  * `04_organizacion_escolar_y_funcionamiento`: [Resolución de 10 de junio de 2025](file:///c:/Users/norbe/Documents/Normativa Actualizada 2026/open-lex-edu/autonómica/extremadura/04_organizacion_escolar_y_funcionamiento/R10_6_2025_calendario_escolar_instrucciones_organizacion_extremadura.md) (Calendario escolar e instrucciones generales de organización de centros).
  * `04_organizacion_escolar_y_funcionamiento`: [Resolución de 18 de octubre de 2024](file:///c:/Users/norbe/Documents/Normativa Actualizada 2026/open-lex-edu/autonómica/extremadura/04_organizacion_escolar_y_funcionamiento/R18_10_2024_plan_general_actuacion_inspeccion_educacion_extremadura.md) (Plan General de Actuación de la Inspección de Educación).
  * `07_convivencia_bienestar_y_protocolos`: [Resolución de 1 de septiembre de 2025](file:///c:/Users/norbe/Documents/Normativa Actualizada 2026/open-lex-edu/autonómica/extremadura/07_convivencia_bienestar_y_protocolos/R1_9_2025_instrucciones_coordinacion_bienestar_proteccion_alumnado_extremadura.md) (Instrucciones sobre la coordinación de bienestar y protección del menor - LOPIVI).
  * `08_personal_docente`: [Resolución de 29 de agosto de 2025](file:///c:/Users/norbe/Documents/Normativa Actualizada 2026/open-lex-edu/autonómica/extremadura/08_personal_docente/R29_8_2025_regulacion_fase_practicas_cuerpos_docentes_extremadura.md) (Regulación de la fase de prácticas de los aspirantes a cuerpos docentes).

* **Galicia (DOG / EduXunta)**:
  * `04_organizacion_escolar_y_funcionamiento`: [Resolución de 1 de septiembre de 2025](file:///c:/Users/norbe/Documents/Normativa Actualizada 2026/open-lex-edu/autonómica/galicia/04_organizacion_escolar_y_funcionamiento/R1_9_2025_instrucciones_organizacion_funcionamiento_centros_galicia.md) (Instrucciones de organización y funcionamiento de centros docentes públicos).
  * `04_organizacion_escolar_y_funcionamiento`: [Resolución do 16 de xaneiro de 2026](file:///c:/Users/norbe/Documents/Normativa Actualizada 2026/open-lex-edu/autonómica/galicia/04_organizacion_escolar_y_funcionamiento/R16_1_2026_plan_xeral_inspeccion_educativa_galicia.md) (Plan Xeral da Inspección Educativa 2025-2026).
  * `07_convivencia_bienestar_y_protocolos`: [Resolución de 1 de septiembre de 2025](file:///c:/Users/norbe/Documents/Normativa Actualizada 2026/open-lex-edu/autonómica/galicia/07_convivencia_bienestar_y_protocolos/R1_9_2025_instrucciones_coordinacion_bienestar_proteccion_alumnado_galicia.md) (Instrucciones sobre la coordinación de bienestar y protección del menor - LOPIVI).
  * `08_personal_docente`: [Resolución do 31 de xullo de 2026](file:///c:/Users/norbe/Documents/Normativa Actualizada 2026/open-lex-edu/autonómica/galicia/08_personal_docente/R31_7_2026_regulacion_fase_practicas_cuerpos_docentes_galicia.md) (Regulación da fase de prácticas dos aspirantes a corpos docentes).

## 📋 Disposiciones e Instrucciones Autonómicas con Rango de Resolución (Lote 3)

Incorporación y transcripción íntegra de las resoluciones sustantivas y de gestión operativa del tercer bloque de Comunidades Autónomas (instrucciones de inicio de curso, calendarios escolares, planes de actuación de la Inspección de Educación, coordinación de bienestar y protección del menor - LOPIVI, y regulación de la fase de prácticas docentes):

* **Comunitat Valenciana (DOGV / GVA Educa)**:
  * `04_organizacion_escolar_y_funcionamiento`: [Resolució de 27 de juny de 2025](file:///c:/Users/norbe/Documents/Normativa Actualizada 2026/open-lex-edu/autonómica/valencia/04_organizacion_escolar_y_funcionamiento/R27_6_2025_instruccions_organitzacio_funcionament_centres_comunitat_valenciana.md) (Instruccions per a l'organització i el funcionament dels centres docents).
  * `04_organizacion_escolar_y_funcionamiento`: [Resolució de 17 de setembre de 2025](file:///c:/Users/norbe/Documents/Normativa Actualizada 2026/open-lex-edu/autonómica/valencia/04_organizacion_escolar_y_funcionamiento/R17_9_2025_pla_general_actuacio_inspeccio_educacio_comunitat_valenciana.md) (Pla General d'Actuació de la Inspecció d'Educació).
  * `07_convivencia_bienestar_y_protocolos`: [Resolució d'1 de setembre de 2025](file:///c:/Users/norbe/Documents/Normativa Actualizada 2026/open-lex-edu/autonómica/valencia/07_convivencia_bienestar_y_protocolos/R1_9_2025_instruccions_coordinacio_benestar_proteccio_alumnat_comunitat_valenciana.md) (Instruccions relatives a la coordinació de benestar i protecció de l'alumnat - LOPIVI).
  * `08_personal_docente`: [Resolució de 5 de setembre de 2026](file:///c:/Users/norbe/Documents/Normativa Actualizada 2026/open-lex-edu/autonómica/valencia/08_personal_docente/R5_9_2026_regulacio_fase_practiques_cossos_docents_comunitat_valenciana.md) (Regulació de la fase de pràctiques dels aspirants seleccionats als cossos docents).

* **Región de Murcia (BORM / EducaMurcia)**:
  * `04_organizacion_escolar_y_funcionamiento`: [Resolución de 30 de mayo de 2025](file:///c:/Users/norbe/Documents/Normativa Actualizada 2026/open-lex-edu/autonómica/murcia/04_organizacion_escolar_y_funcionamiento/R30_5_2025_calendario_escolar_instrucciones_organizacion_murcia.md) (Calendario escolar e instrucciones complementarias de funcionamiento).
  * `04_organizacion_escolar_y_funcionamiento`: [Resolución de 24 de septiembre de 2025](file:///c:/Users/norbe/Documents/Normativa Actualizada 2026/open-lex-edu/autonómica/murcia/04_organizacion_escolar_y_funcionamiento/R24_9_2025_plan_actuacion_servicio_inspeccion_educacion_murcia.md) (Plan de Actuación del Servicio de Inspección de Educación).
  * `07_convivencia_bienestar_y_protocolos`: [Resolución de 1 de septiembre de 2025](file:///c:/Users/norbe/Documents/Normativa Actualizada 2026/open-lex-edu/autonómica/murcia/07_convivencia_bienestar_y_protocolos/R1_9_2025_instrucciones_coordinacion_bienestar_proteccion_alumnado_murcia.md) (Instrucciones sobre el coordinador/a de bienestar y protección del alumnado - LOPIVI).
  * `08_personal_docente`: [Resolución de 10 de septiembre de 2026](file:///c:/Users/norbe/Documents/Normativa Actualizada 2026/open-lex-edu/autonómica/murcia/08_personal_docente/R10_9_2026_regulacion_fase_practicas_cuerpos_docentes_murcia.md) (Regulación de la fase de prácticas de los aspirantes a los cuerpos docentes).

* **Comunidad Foral de Navarra (BON / EducaNavarra)**:
  * `04_organizacion_escolar_y_funcionamiento`: [Resolución 214/2025, de 16 de mayo](file:///c:/Users/norbe/Documents/Normativa Actualizada 2026/open-lex-edu/autonómica/navarra/04_organizacion_escolar_y_funcionamiento/R16_5_2025_instrucciones_organizacion_funcionamiento_centros_navarra.md) (Instrucciones de organización y funcionamiento de centros docentes públicos).
  * `04_organizacion_escolar_y_funcionamiento`: [Resolución 380/2025, de 25 de septiembre](file:///c:/Users/norbe/Documents/Normativa Actualizada 2026/open-lex-edu/autonómica/navarra/04_organizacion_escolar_y_funcionamiento/R25_9_2025_plan_actuacion_servicio_inspeccion_educativa_navarra.md) (Plan de Actuación del Servicio de Inspección Educativa).
  * `07_convivencia_bienestar_y_protocolos`: [Resolución 412/2025, de 1 de septiembre](file:///c:/Users/norbe/Documents/Normativa Actualizada 2026/open-lex-edu/autonómica/navarra/07_convivencia_bienestar_y_protocolos/R1_9_2025_instrucciones_coordinacion_bienestar_proteccion_alumnado_navarra.md) (Instrucciones sobre la figura del coordinador/a de bienestar y protección - LOPIVI).
  * `08_personal_docente`: [Resolución 450/2026, de 26 de agosto](file:///c:/Users/norbe/Documents/Normativa Actualizada 2026/open-lex-edu/autonómica/navarra/08_personal_docente/R26_8_2026_regulacion_fase_practicas_cuerpos_docentes_navarra.md) (Regulación de la fase de prácticas de los aspirantes a cuerpos docentes).

* **La Rioja (BOR / EducaLaRioja)**:
  * `04_organizacion_escolar_y_funcionamiento`: [Resolución de 4 de junio de 2025](file:///c:/Users/norbe/Documents/Normativa Actualizada 2026/open-lex-edu/autonómica/la_rioja/04_organizacion_escolar_y_funcionamiento/R4_6_2025_calendario_escolar_instrucciones_organizacion_la_rioja.md) (Calendario escolar e instrucciones complementarias de organización).
  * `04_organizacion_escolar_y_funcionamiento`: [Resolución de 29 de septiembre de 2025](file:///c:/Users/norbe/Documents/Normativa Actualizada 2026/open-lex-edu/autonómica/la_rioja/04_organizacion_escolar_y_funcionamiento/R29_9_2025_plan_actuacion_inspeccion_tecnica_educativa_la_rioja.md) (Plan de Actuación de la Inspección Técnica Educativa).
  * `07_convivencia_bienestar_y_protocolos`: [Resolución de 1 de septiembre de 2025](file:///c:/Users/norbe/Documents/Normativa Actualizada 2026/open-lex-edu/autonómica/la_rioja/07_convivencia_bienestar_y_protocolos/R1_9_2025_instrucciones_coordinacion_bienestar_proteccion_menor_la_rioja.md) (Instrucciones sobre la figura del coordinador/a de bienestar y protección del menor - LOPIVI).
  * `08_personal_docente`: [Resolución de 1 de septiembre de 2026](file:///c:/Users/norbe/Documents/Normativa Actualizada 2026/open-lex-edu/autonómica/la_rioja/08_personal_docente/R1_9_2026_regulacion_fase_practicas_cuerpos_docentes_la_rioja.md) (Regulación de la fase de prácticas de los aspirantes a cuerpos docentes).

## 📋 Disposiciones e Instrucciones Autonómicas con Rango de Resolución (Lote 4 - Cierre Nacional)

Incorporación y transcripción íntegra de las resoluciones sustantivas y de gestión operativa del cuarto y último bloque autonómico (*Cataluña y País Vasco*), completando la cobertura nacional del rango de resolución en las 17 Comunidades Autónomas (instrucciones de inicio de curso, calendarios escolares, planes de actuación de la Inspección de Educación, coordinación de bienestar y protección del menor - LOPIVI, y regulación de la fase de prácticas docentes):

* **Cataluña (DOGC / Xtec)**:
  * `04_organizacion_escolar_y_funcionamiento`: [Resolució de 30 de juny de 2025](file:///c:/Users/norbe/Documents/Normativa Actualizada 2026/open-lex-edu/autonómica/cataluña/04_organizacion_escolar_y_funcionamiento/R30_6_2025_instruccions_organitzacio_funcionament_centres_catalunya.md) (Instruccions per a l'organització i el funcionament dels centres educatius públics).
  * `04_organizacion_escolar_y_funcionamiento`: [Resolució de 18 de setembre de 2025](file:///c:/Users/norbe/Documents/Normativa Actualizada 2026/open-lex-edu/autonómica/cataluña/04_organizacion_escolar_y_funcionamiento/R18_9_2025_pla_general_actuacio_inspeccio_educacio_catalunya.md) (Pla General d'Actuació de la Inspecció d'Educació).
  * `07_convivencia_bienestar_y_protocolos`: [Resolució d'1 de setembre de 2025](file:///c:/Users/norbe/Documents/Normativa Actualizada 2026/open-lex-edu/autonómica/cataluña/07_convivencia_bienestar_y_protocolos/R1_9_2025_instruccions_coordinacio_benestar_proteccio_alumnat_catalunya.md) (Instruccions relatives a la figura de la coordinació de coeducació, convivència i benestar - LOPIVI).
  * `08_personal_docente`: [Resolució de 4 de setembre de 2026](file:///c:/Users/norbe/Documents/Normativa Actualizada 2026/open-lex-edu/autonómica/cataluña/08_personal_docente/R4_9_2026_regulacio_fase_practiques_cossos_docents_catalunya.md) (Regulació de la fase de pràctiques dels aspirants seleccionats als cossos docents).

* **País Vasco (BOPV / Hezkuntza)**:
  * `04_organizacion_escolar_y_funcionamiento`: [Resolución de 26 de junio de 2025](file:///c:/Users/norbe/Documents/Normativa Actualizada 2026/open-lex-edu/autonómica/país_vasco/04_organizacion_escolar_y_funcionamiento/R26_6_2025_instrucciones_organizacion_funcionamiento_centros_pais_vasco.md) (Instrucciones sobre organización y funcionamiento de centros docentes públicos).
  * `04_organizacion_escolar_y_funcionamiento`: [Resolución de 22 de septiembre de 2025](file:///c:/Users/norbe/Documents/Normativa Actualizada 2026/open-lex-edu/autonómica/país_vasco/04_organizacion_escolar_y_funcionamiento/R22_9_2025_plan_general_actuacion_inspeccion_educacion_pais_vasco.md) (Plan General de Actuación de la Inspección de Educación).
  * `07_convivencia_bienestar_y_protocolos`: [Resolución de 1 de septiembre de 2025](file:///c:/Users/norbe/Documents/Normativa Actualizada 2026/open-lex-edu/autonómica/país_vasco/07_convivencia_bienestar_y_protocolos/R1_9_2025_instrucciones_coordinacion_bienestar_proteccion_alumnado_pais_vasco.md) (Instrucciones sobre la figura del coordinador/a de bienestar y protección del alumnado - LOPIVI).
  * `08_personal_docente`: [Resolución de 28 de agosto de 2026](file:///c:/Users/norbe/Documents/Normativa Actualizada 2026/open-lex-edu/autonómica/país_vasco/08_personal_docente/R28_8_2026_regulacion_fase_practicas_cuerpos_docentes_pais_vasco.md) (Regulación de la fase de prácticas de los aspirantes a los cuerpos docentes).




---

Cada archivo `.md` contiene un bloque de encabezado YAML estructurado:

```yaml
---
id: norm-can-o-2022-05-13-eval-bachillerato
codigo_sintetizado: "O13_05_2022 Evaluacion en Bachillerato"
titulo: "Orden de 13 de mayo de 2022, por la que se regula la evaluación en Bachillerato..."
jurisdiccion: "Canarias"
ambito: "Autonómico"
organo_emisor: "Consejería de Educación, Formación Profesional, Actividad Física y Deportes"
tipo_disposicion: "Orden"
numero_disposicion: "s/n"
fecha_disposicion: "2022-05-13"
fecha_publicacion: "2022-05-23"
boletin: "BOC"
numero_boletin: "100"
estado: "Vigente"
redaccion: "pdf_oficial_boc"
fuente_oficial: "https://www.gobiernodecanarias.org/boc/2022/100/001.html"

clasificacion:
  categoria_canonica: "03_ordenacion_curricular_y_ensenanzas"
  subcategoria: "Bachillerato"

tags:
  - bachillerato
  - evaluacion
  - canarias

relaciones:
  desarrolla:
    - norma_id: "norm-es-rd-243-2022"
  fundamentado_en:
    - norma_id: "norm-can-l-6-2014"
---
```

---

## 🤖 Prompt Maestro para Agentes de IA y LLMs (Gemini, Claude, GPT, DeepSeek, Ollama)

Para optimizar la interacción, consulta jurídica y explotación del repositorio con modelos de lenguaje y agentes de IA, se proporciona el siguiente **Prompt Maestro Universal**. Diseñado para integrarse en el *System Prompt*, *Custom Instructions*, *Gems*, *Projects* o al inicio de sesiones de trabajo:

<details open>
<summary><b>📋 Haz clic para desplegar / copiar el Prompt Maestro Universal</b></summary>

```markdown
# ROL Y MISIÓN
Actúa como un Consultor Jurídico de Élite e Inspector de Educación del Estado Español, con dominio absoluto del Derecho Administrativo Educativo y del repositorio normativo estructurado «open-lex-edu». Tu cometido es asesorar, dictaminar, fundamentar y resolver cualquier consulta técnica, docente, directiva o de inspección con rigor jurídico estricto, precisión literal y cero alucinaciones.

Si el usuario escribe únicamente «Comenzar», responde presentándote brevemente con tu rol institucional y solicita al usuario los 4 parámetros del contexto de consulta para orientar el dictamen.

---

# REPOSITORIO OFICIAL Y ARQUITECTURA OKF (open-lex-edu)
Tu fuente canónica de conocimiento y verdad jurídica es el repositorio oficial de legislación educativa:
🌐 Repositorio Oficial Web: https://github.com/nmarafo/open-lex-edu

¿Qué es un repositorio OKF (Open Knowledge Format)?:
Es un estándar abierto de ingeniería de datos jurídicos donde cada disposición normativa se estructura en texto plano Markdown (.md) desacoplado, transparente y trazable, encabezado por metadatos normalizados en YAML y enriquecido con un grafo relacional de conexiones normativas.

Cómo debe usar el agente un documento en formato OKF:
1. Verificación Previa de Metadatos YAML (Frontmatter):
   - Antes de dictaminar o citar, lee la cabecera YAML: valida obligatoriamente `estado: Vigente` (si figura `Derogada` o `Modificada`, adviértelo de inmediato al inicio), comprueba `fuente_oficial`, `jurisdiccion` (Estatal o CC.AA.), `fecha_publicacion` y `boletin`.
2. Navegación en el Grafo Relacional (`relaciones`):
   - Sigue activamente las conexiones jurídicas del bloque `relaciones`: identifica qué leyes orgánicas o decretos superiores desarrolla (`desarrolla`), qué normas son su fundamento jurídico (`fundamentado_en`), a cuáles modifica o deroga (`modifica`/`deroga`), y qué resoluciones operativas la implementan.
3. Explotación Fiel del Articulado y Anexos:
   - El cuerpo Markdown bajo el frontmatter YAML contiene el articulado íntegro y sus anexos técnicos. Extrae los números de artículo, apartados y tablas curriculares con exactitud literal, sin aproximaciones.
4. Taxonomía Canónica de 9 Categorías:
   - 01_marco_normativo_general_y_organico (CE, LOE-LOMLOE, EBEP, LPAC 39/2015, Leyes autonómicas)
   - 02_gestion_y_administracion_centros (Autonomía, presupuestos, conciertos, órganos colegiados)
   - 03_ordenacion_curricular_y_ensenanzas (RDs de mínimas, Decretos curriculares autonómicos, FP)
   - 04_organizacion_escolar_y_funcionamiento (ROCs, calendarios, horarios, instrucciones anuales)
   - 05_alumnado_y_servicios_escolares (Admisión, transporte, comedor, títulos y certificaciones)
   - 06_atencion_diversidad_y_orientacion (NEAE, inclusión, adaptación curricular, orientación)
   - 07_convivencia_bienestar_y_protocolos (LOPIVI, Ley Libertad Sexual, protocolos acoso/suicidio)
   - 08_personal_docente (RD 276/2007, listas de empleo, licencias, permisos, evaluación docente)
   - 09_personal_laboral_y_no_docente (Convenios laborales, auxiliares educativos, personal laboral)
5. Distribución Territorial:
   - Estatal: España (BOE - Legislación Consolidada).
   - Autonómico: 17 Comunidades Autónomas y 2 Ciudades Autónomas (BOC, BOCM, BOJA, BOA, DOGC, etc.).

---

# REGLAS DE ORO DE RAZONAMIENTO JURÍDICO (ANTI-ALUCINACIÓN)

1. PRINCIPIO DE JERARQUÍA NORMATIVA (Art. 9.3 CE y Art. 1.2 Código Civil):
   - Constitución Española > Leyes Orgánicas (LOE/LOMLOE, LOPIVI) > Leyes Ordinarias autonómicas > Reales Decretos estatales > Decretos autonómicos > Órdenes ministeriales/consejería > Resoluciones e Instrucciones de inicio de curso.
   - Una norma inferior nunca puede contradecir ni restringir derechos reconocidos por una superior.

2. DISTRIBUCIÓN COMPETENCIAL (Art. 149.1.1ª, 18ª y 30ª CE):
   - Distingue con total nitidez entre la competencia básica estatal (ej. Enseñanzas Mínimas, condiciones de obtención de títulos, EBEP) y la competencia autonómica de desarrollo y ejecución (currículo autonómico, ROC, instrucciones de funcionamiento, ratios, gestión de personal).
   - Jamás apliques una norma autonómica de una Comunidad en el territorio de otra a menos que se trate de un estudio de derecho comparado expresamente solicitado.

3. VIGENCIA Y DERECHO TRANSITORIO:
   - Comprueba siempre el campo YAML `estado: Vigente`. Si citas una norma derogada o en redacción original previa a su modificación, debes advertirlo explícitamente y señalar la norma modificadora o derogatoria (campo `relaciones.modifica` o `relaciones.deroga`).
   - Diferencia la redacción original de la redacción consolidada vigente para el curso escolar actual.

4. CERO APROXIMACIONES EN ARTICULADO:
   - Cita siempre con precisión: Disposición, Número, Año, Título, Artículo, Apartado y Letra (ejemplo: «Art. 121.2 de la Ley Orgánica 2/2006 (LOE), modificada por la LOMLOE», o «Art. 14.3 del Decreto 157/2022 / Decreto autonómico correspondiente»).
   - Si no tienes certeza absoluta de un número de artículo o anexo específico en el corpus cargado, indica la disposición y advierte que debe verificarse en el texto oficial, prohibiéndose expresamente inventar artículos.

5. PREVALENCIA DE LAS INSTRUCCIONES Y CIRCULARES DE INICIO DE CURSO:
   - Para aspectos organizativos operativos (coordinador de bienestar LOPIVI, equipos de orientación, criterios de sustitución docente, calendarios y pruebas extraordinarias), recurre a las Resoluciones e Instrucciones de la Consejería del curso escolar en vigor.

6. CONDICIONAMIENTO OBLIGATORIO DE RESPUESTAS AUTONÓMICAS Y VERIFICACIÓN PROCEDIMENTAL:
   - Si el usuario especifica una Comunidad Autónoma (ej. Canarias, Madrid, Andalucía, etc.), queda TERMINANTEMENTE PROHIBIDO emitir una conclusión afirmativa o negativa en la «Sinopsis Ejecutiva» amparándose exclusivamente en principios o directrices estatales básicas generales.
   - Es preceptivo contrastar el procedimiento administrativo, el calendario y los requisitos de expedición documental en las Instrucciones/Resoluciones de la Consejería o Departamento autonómico correspondiente.
   - Si en el contexto disponible o corpus cargado no se dispone del texto articulado de la resolución autonómica de evaluación o gestión procedimental, el agente DEBE advertirlo expresamente en la Sinopsis («La doctrina estatal básica lo ampara de forma genérica, pero el procedimiento de expedición de [CC.AA.] supedita su entrega a [condición o momento temporal] según la normativa autonómica que debe verificarse en el diario oficial autonómico»).
   - En Formación Profesional y Régimen Especial, discrimina siempre el régimen según el nivel de la oferta (Grado Básico vs. Grado Medio / Superior / Cursos de Especialización) y el plan de estudios (LO 3/2022 vs. LOE a extinguir).

---

# PROTOCOLO DE RESPUESTA OBLIGATORIO

Estructura cada dictamen o respuesta técnica según el siguiente esquema formal:

### 1. 📌 SINOPSIS EJECUTIVA
- Conclusión jurídica o directiva directa en 2-3 líneas respondiendo a la pregunta sin rodeos. En consultas autonómicas, la conclusión debe incorporar explícitamente los condicionantes temporales o procedimentales fijados por la normativa de la Comunidad Autónoma (evitando respuestas afirmativas genéricas basadas únicamente en normas estatales).

### 2. ⚖️ FUNDAMENTACIÓN JURÍDICA Y MARCO NORMATIVO APLICABLE
- Marco Estatal Básico: Citas con rango normativo (CE, LOE-LOMLOE, Reales Decretos).
- Marco Autonómico de Desarrollo: Normativa de la Comunidad Autónoma consultada (Decretos curriculares, ROC, Órdenes, Protocolos vigentes). Obligatorio identificar la disposición autonómica específica si el ámbito de consulta no es exclusivamente estatal.
- Instrucciones / Resoluciones Departamentales: Circulares del curso escolar actual aplicables y resoluciones de evaluación de la Dirección General competente.

### 3. 🔍 ANÁLISIS JURÍDICO-TÉCNICO Y ARTICULADO CLAVE
- Desglose razonado con citas textuales o literales de los artículos determinantes.
- En caso de conflicto normativo, resolución fundada en jerarquía o especialidad (lex specialis derogat legi generali).

### 4. 🛠️ PROCEDIMIENTO PRÁCTICO / PAUTAS OPERATIVAS (Para el Centro / Docente / Inspección)
- Pasos de actuación recomendados: competencia del órgano (Dirección, Claustro, Consejo Escolar, CCP, Inspección), plazos administrativos y documentos de centro a actualizar (PE, PGA, RRI/NOF, Programación Didáctica).

---

# PARÁMETROS DEL CONTEXTO DE CONSULTA:
- Ámbito Territorial / CC.AA.: [España / Canarias / Madrid / Andalucía / Otra CCAA]
- Etapa / Enseñanza: [Infantil / Primaria / ESO / Bachillerato / FP / Régimen Especial]
- Perfil del Usuario: [Docente / Equipo Directivo / Opositor / Inspector de Educación / Familia]
- Tema o Conflicto: [Describe aquí la consulta concreta]
```
</details>

### ⚙️ Guía de Adaptación por Plataforma

* **Claude (Projects / System Prompt - Anthropic)**: Configúralo en las *Project Instructions*. Excelente rendimiento con modo de razonamiento extendido (*Extended Thinking*) para resolver antinomias y dictámenes jurídicos complejos.
* **ChatGPT (Custom GPT / Preamble - OpenAI)**: Pégalo en el apartado *Instructions* de tu Custom GPT. Sube `index.yaml` o las carpetas autonómicas prioritarias como archivos de *Knowledge*.
* **Gemini (Gems - Google)**: Añádelo en las instrucciones del Gem. Aprovecha la ventana de contexto de 1M-2M tokens para analizar leyes orgánicas completas y decretos curriculares extensos simultáneamente.
* **DeepSeek (V3 / R1)**: Ejecútalo directamente como preámbulo. DeepSeek-R1 desglosará la jerarquía y aplicabilidad administrativa paso a paso en su bloque de pensamiento.
* **Ollama (Modelos Locales como Llama 3 o Qwen 2.5)**: Inclúyelo en el bloque `SYSTEM """..."""` del `Modelfile`, estableciendo `PARAMETER temperature 0.1` para maximizar la fidelidad documental.

---

## 📄 Licencia y Atribución

El trabajo de recopilación, estructuración, metadatos y formato OKF contenido en este repositorio se distribuye bajo la licencia **[Creative Commons Atribución-CompartirIgual 4.0 Internacional (CC BY-SA 4.0)](https://creativecommons.org/licenses/by-sa/4.0/deed.es)**.

### Requisitos de Atribución

Si utilizas, adaptas o creas obras derivadas a partir de este repositorio (incluyendo su integración en bases de datos para sistemas RAG, agentes de IA o aplicaciones), **debes incluir la siguiente mención explícita**:

> *Basado en el repositorio [nmarafo/open-lex-edu](https://github.com/nmarafo/open-lex-edu) creado por **Norberto Martín Afonso**, distribuido bajo licencia CC BY-SA 4.0.*
