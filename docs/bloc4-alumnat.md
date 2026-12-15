# Bloc 4. Planificació de l'execució

## Convertir un avantprojecte alié en un pla executable

En este bloc assumireu la custòdia del projecte dissenyat per una altra parella. La vostra responsabilitat no és refer-lo segons els vostres gustos, sinó entendre'l, detectar buits i convertir-lo en un **pla que una tercera parella puga executar**.

Disposareu de **9 hores, en tres sessions**. Treballareu sobre la versió del Dossier 2 identificada en l'acta de traspàs. Les consultes a l'equip autor, els canvis d'abast i les decisions noves quedaran registrats en GitHub. El resultat és un pla mínim executable: prou detallat per començar, provar i controlar, sense repetir informació ja validada.

## Resultat del bloc

Preparareu el [Pla del projecte](bloc4-pla-projecte.md), amb:

- auditoria d'entrada i línia base acceptada;
- lliurables, descomposició del treball i tasques executables;
- dependències, prioritats, estimacions, recursos i responsabilitats;
- cronograma elaborat amb GanttProject, fites, iteracions i valoració econòmica;
- permisos, riscos i procediments d'execució;
- tauler d'issues, criteris de finalització i política de versions;
- plans de proves, qualitat i desplegament;
- tasques, estimacions i proves per als [mínims dels mòduls](condicions-tecniques.md);
- procediments per a incidències, canvis, seguiment i participació de persones usuàries;
- matriu de traçabilitat, evidències individuals i acta de traspàs;
- una prova del pla de desplegament amb una pàgina estàtica mínima, el registre de dos publicacions i els ajustos justificats al pla.

En el repositori definitiu, els tres fitxers que completeu són `docs/03-planificacio/pla-projecte.md`, `pla-proves.md` i `pla-desplegament.md`. La versió acceptada es marcarà com `pla-v1.0`.

## Com s'avaluarà

La programació establix dos instruments: `PR-Q.4.1.x`, **Pla d'execució del projecte**, que observa RA3.a–e i pesa un **10 %** del mòdul; i `DO-Q.4.2.x`, **Planificació i traspàs al desenvolupador**, que observa RA3.f–h i pesa un **5 %**. Consulteu les [rúbriques del pla i del traspàs](bloc4-rubriques.md) abans de començar.

Les rúbriques valoren només els productes i actuacions demanats; després indiquen quins CA permet observar cada evidència. Els procediments de seguiment i control són necessaris per al traspàs i generen retorn formatiu sobre RA4, però no afigen una qualificació nova en este bloc.

## Seqüència

| Sessió | Pregunta principal | Evidència |
| --- | --- | --- |
| [1. Rebre i descompondre](bloc4-sessio1.md) | Què hem rebut i en quines unitats executables es convertix? | Auditoria, línia base, lliurables i EDT |
| [2. Ordenar, estimar i preparar el control](bloc4-sessio2.md) | En quin ordre, amb quins recursos i com comprovarem el treball? | Dependències, estimacions, riscos, proves i desplegament |
| [3. Organitzar, provar i traspassar](bloc4-sessio3.md) | Pot una tercera parella començar sense reconstruir el pla? | Issues, fites, prova de desplegament, pla revisat i traspàs |

Les guies de [control](bloc4-sessio4.md) i [prova de desplegament](bloc4-sessio5.md) són recursos integrats en les sessions 2 i 3; no són sessions addicionals.

## Regles del relleu

- L'equip autor conserva l'autoria; la parella planificadora assumix la custòdia.
- Una ambigüitat no es resol per conversa informal: s'obri una issue o es registra en l'acta.
- Un canvi de línia base necessita motiu, impacte i decisió visible.
- Les issues concretes les crea la parella planificadora a partir de les plantilles del repositori.
- Cada membre ha de poder explicar el pla global i acreditar aportacions pròpies.

## Punt de control

El pla serà **apte per executar**, **apte amb ajustos** o **retornat a planificació**. Superar el punt de control no significa que totes les estimacions siguen exactes: significa que són justificades, que les dependències i els riscos són visibles i que una altra parella pot començar sense reconstruir el projecte.

La versió acceptada es marcarà com `pla-v1.0` i es traspassarà a la parella prototipadora. GitHub conservarà el treball i les evidències; en Aules s'entregarà l'enllaç immutable indicat pel professorat.
