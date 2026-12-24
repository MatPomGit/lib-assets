# Architektura

Pakiet Unity Package Manager (`Packages/com.matpom.assets`) jest jedynym właścicielem implementacji. Brak modułu Runtime i dodatkowych pakietów. Jeden moduł edytora (ModelIntake) wykorzystuje ModelImporter i AssetDatabase, buduje prefab z zachowanym modelem w scenie podglądowej oraz raport bez edycji źródeł.

Przepływ: wybrane źródła → wykrycie importera → odczyt metadanych i geometrii → wrapper prefab → intake.json. Katalog wyniku zawiera GUID źródła i hash zależności. Idempotencja weryfikuje powiązanie raportu z prefabem i jego hash; zmienionych wyników nie nadpisujemy.

[Podział](docs/architecture/components.md), [przepływ](docs/architecture/data-flow.md), [dystrybucja](docs/architecture/distribution.md), [kontrakty](docs/contracts.md). Bazowy import OBJ i testy konsumenta w Linux potwierdzone; Windows/FBX pozostają NOT_RUN.

Generator demonstracyjny produkuje oryginalną, lokalną geometrię OBJ i przeprowadza ją przez ten sam ModelIntake. Nie jest wymagany żaden zewnętrzny zasób.
