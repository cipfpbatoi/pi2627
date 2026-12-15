# Sessió 3. Organitzar l'execució

## Propòsit

Preparar un sistema de treball que permeta a una altra parella executar el pla i mostrar el progrés real.

## Què heu d'emplenar hui

[Sessió 3](./imagenes/04/sessio-3-organitzar-execucio-projecte.png)

Reviseu l'apartat **6** i els esborranys, completeu els apartats **7 i 10–17**, i finalitzeu `pla-proves.md` i `pla-desplegament.md`. Deixeu preparades les issues, fites i tauler; executeu la prova de desplegament, completeu `traspassos/02-pla-a-prototip.md` i creeu `pla-v1.0` només després de l'acceptació docent.

## Resultat que ha de quedar al final de la sessió

El tauler que heu preparat fins ara és un **esborrany de planificació**. Hui heu de convertir-lo en un sistema que la parella prototipadora puga usar:

- les **issues** expliquen què cal fer i com es comprovarà;
- el **Project de GitHub** mostra l'estat i la prioritat del treball;
- el **diagrama de Gantt** mostra quan es farà, les dependències i les fites;
- el **Pla del projecte** justifica l'ordre, la capacitat i les convencions.

No copieu tota la descripció en els quatre llocs. Useu el mateix identificador (`PT-01`, `PT-02`...) i l'enllaç a la issue per mantindre la traçabilitat.

## 1. Passeu el tauler actual a treball executable

[Organització](./imagenes/04/organitzacio-execucio-equip.png)

Reviseu cada targeta, fila o nota del tauler que ja teniu i decidiu:

1. **Issue:** és una tasca executable amb un resultat comprovable.
2. **Agrupació:** és un lliurable o paquet massa gran; dividiu-lo en diverses issues.
3. **Informació:** és un risc, una decisió, un requisit o una prova; relacioneu-lo amb les issues afectades, però no el convertiu automàticament en una tasca.
4. **Fora d'abast o duplicat:** marqueu la decisió en el pla i no creeu una issue inútil.

Una issue ha de poder completar-se i revisar-se com una unitat. Eviteu tant una issue per cada detall menut com una única issue anomenada «fer el *backend*» o «fer la web».

## 2. Creeu i completeu les issues en GitHub

Useu el formulari **Tasca** de la plantilla. Poseu l'identificador al títol, per exemple `[Tasca] PT-07 · Validar l'accés amb credencials incorrectes`, i completeu:

- resultat esperat;
- origen: requisit, lliurable o decisió;
- criteris d'acceptació i proves;
- dependències, riscos i recursos;
- estimació en hores o interval;
- evidència que quedarà.

En cada issue indiqueu també:

- **persona responsable** en `Assignees` i persona que la revisarà en la descripció;
- **fita** o iteració en què ha de quedar un resultat verificable;
- **Project** enllaçat al repositori;
- les etiquetes que corresponguen.

### Etiquetes comunes

Si una etiqueta no existix, creeu-la des d'**Issues → Labels** abans d'aplicar-la. Mantingueu una classificació curta i comuna:

| Família | Etiquetes | Regla |
| --- | --- | --- |
| Tipus | `tasca`, `incidència`, `canvi`, `traspàs` | Exactament una segons el formulari utilitzat |
| Àmbit | `àmbit: client`, `àmbit: servidor`, `àmbit: dades`, `àmbit: interfície`, `àmbit: desplegament`, `àmbit: documentació` | Una o més només quan siguen aplicables |

No creeu etiquetes per a l'estat, la prioritat o la iteració: eixa informació va en els camps del Project o en la fita. Les etiquetes `incidència`, `canvi` i `traspàs` s'usen amb els formularis específics, no per classificar tasques ordinàries.

## 3. Prepareu el Project de GitHub

Afegiu totes les issues executables al mateix Project i completeu, com a mínim:

| Camp | Valors o criteri |
| --- | --- |
| Estat | `Pendent`, `En curs`, `En revisió`, `Fet` |
| Prioritat | alta, mitjana o baixa, justificada per valor, risc i dependències |
| Fita/iteració | la mateixa que apareix en la issue i en el Gantt |
| Estimació | la mateixa xifra o interval que apareix en la issue |

En el moment del traspàs, les tasques futures estaran normalment en `Pendent`; només el treball realment completat en esta fase pot aparéixer com a `Fet`. El Project mostra l'estat viu, no substituïx el contingut de la issue.

Si no podeu crear o editar el Project per permisos, comuniqueu la incidència al professorat; no obriu un tauler alternatiu que trenque la traçabilitat.

## 4. Construïu el diagrama de Gantt

Heu de crear-lo amb **[GanttProject](https://www.ganttproject.biz/free-gantt-chart-software)**. La versió d'escriptori és gratuïta i de codi obert, funciona en Windows, macOS i Linux i no requerix registre ni subscripció. Només useu una ferramenta diferent si el professorat ha autoritzat una adaptació tècnica o d'accessibilitat.

Ordeneu les tasques segons dependències i capacitat. Definiu les fites com a resultats verificables, no com a dates sense producte. Cada iteració ha d'acabar amb un increment o una prova observable i ha de reservar temps per integrar, documentar, provar i corregir.

Cada fila del Gantt ha de mostrar, com a mínim:

- identificador i número de issue, per exemple `PT-07 · #24`;
- data d'inici i fi o duració;
- dependències predecessores;
- persona responsable;
- iteració i fita corresponent.

Guardeu el fitxer editable com `docs/03-planificacio/recursos/cronograma.gan` i exporteu-lo també com `docs/03-planificacio/recursos/cronograma.pdf`. Enllaceu els dos fitxers des de l'apartat **7** del Pla del projecte i expliqueu les dependències o el camí que condiciona la data final.

GanttProject organitza el calendari per dates i dies de treball. Mantingueu en les issues i en l'apartat 6 les estimacions detallades en hores, i useu el Gantt per distribuir-les entre les sessions o dates lectives disponibles.

Abans de donar-lo per bo, contrasteu-lo amb les hores disponibles de la parella prototipadora. El treball en paral·lel no pot superar la capacitat real i una dependència no pot començar abans que existisca la seua entrada.

## 5. Acordeu responsabilitats i definició de fet

Assigneu una persona responsable de coordinar cada tasca sense convertir-la en propietària exclusiva del coneixement. Indiqueu qui revisarà el resultat. La parella executora podrà redistribuir el treball si registra el canvi.

Acordeu una definició comuna de tasca finalitzada: implementació o documentació revisada, proves superades, criteris d'accessibilitat aplicables, evidència enllaçada i issue actualitzada. Definiu branques, pull requests, revisió, etiquetes i versions del prototip.

## 6. Completeu la resta del tancament

El tauler, les issues i el Gantt no són l'únic resultat de hui. Completeu també, en este ordre:

1. Reviseu l'apartat **6** i completeu els apartats **7 i 10–16** del pla.
2. Finalitzeu `pla-proves.md` i `pla-desplegament.md`.
3. Executeu i registreu les **dues publicacions** de la [prova de desplegament](bloc4-sessio5.md), i corregiu el pla amb allò que descobriu.
4. Cada membre revisa almenys una issue creada per l'altra persona i actualitza la seua evidència individual.
5. La parella prototipadora audita el conjunt i completeu l'apartat **17** i `traspassos/02-pla-a-prototip.md` amb les reserves o consultes reals.
6. Després de l'acceptació docent, creeu l'etiqueta i la *release* `pla-v1.0`. No la creeu abans ni la moveu després.

## Evidència de sessió

Han de quedar enllaçats des del pla el Project, les issues principals, les fites i el Gantt; també han de quedar accessibles els plans de proves i desplegament, la prova de les dos publicacions, l'acta de traspàs i les evidències individuals.

### Checklist abans de demanar la revisió docent

- [ ] Cada element executable del tauler inicial té una issue o una decisió justificada.
- [ ] Cada issue té resultat, traçabilitat, acceptació, prova, dependències, estimació, responsable, revisió, fita i etiquetes.
- [ ] Totes les issues estan en el Project amb l'estat real i una prioritat coherent.
- [ ] El Gantt usa els mateixos identificadors, estimacions, dependències, responsables i fites.
- [ ] El pla explica la capacitat, les convencions, la definició de fet i els procediments de control.
- [ ] La prova de desplegament ha provocat una comprovació o un ajust documentat.
- [ ] El traspàs i les aportacions individuals es poden verificar.

## Comprovació

La parella executora pot seleccionar la primera issue, saber quan començar-la, què ha de produir, qui la revisa i com demostrar que està acabada sense reconstruir el vostre tauler inicial?
