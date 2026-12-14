# Contribuer à Not A Simulator

Merci de votre intérêt ! Toutes les contributions comptent : code, traductions, documentation, tests sur votre modèle d'iPhone, rapports de bugs.

## Par où commencer
- Les issues étiquetées **good first issue** sont prévues pour une première contribution.
- Les issues **help wanted** sont celles où l'aide est la plus utile.
- Une idée plus large ? Ouvrez d'abord une issue pour en discuter avant de coder.

## Installer le projet
Prérequis : un Mac sous macOS 14 ou plus récent, Xcode 16 (ou les Command Line Tools), un iPhone et un câble USB.

```sh
git clone https://github.com/not-a-simulator/not-a-simulator.git
cd not-a-simulator
swift build && swift test
./scripts/bundle.sh   # produit l'app .app
```

## Conventions
- Messages de commit au format [Conventional Commits](https://www.conventionalcommits.org/fr/) (`feat:`, `fix:`, `docs:`…).
- Formatage avec SwiftFormat (`pre-commit` installé via `.pre-commit-config.yaml`).
- Une PR = un sujet. Ajoutez des tests pour toute logique dans `NASCore`.
- Une décision d'architecture ? Elle passe par un ADR dans le dépôt de documentation.

## Signature des commits (DCO)
Nous utilisons le [Developer Certificate of Origin](https://developercertificate.org/) plutôt qu'un CLA. En signant, vous certifiez avoir le droit de soumettre votre code sous licence Apache-2.0. Ajoutez simplement `-s` :

```sh
git commit -s -m "fix: corrige le pointeur en paysage"
```

Cela ajoute la ligne `Signed-off-by: Votre Nom <email>`. La CI refuse les commits non signés.

## Sécurité
Ne signalez jamais une faille dans une issue publique : voir [SECURITY.md](SECURITY.md).

## Code de conduite
Ce projet applique le [Contributor Covenant](CODE_OF_CONDUCT.md). Soyez bienveillant.

## Reconnaissance
Chaque contributeur apparaît dans la page Remerciements du site et dans l'app (À propos).

## Licence
Vos contributions sont publiées sous [Apache-2.0](LICENSE). Le nom et le logo restent régis par [TRADEMARKS.md](TRADEMARKS.md).
