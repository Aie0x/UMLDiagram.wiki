# Représentation du diagram UML

```mermaid
classDiagram
    Brasserie "1" <|-- "0..*" Fournisseur :Livre
    Brasserie "1..*" --|> "1..*"StyleBiere :Brasse
    Brasserie "1..*" --|> "0..*" Vendeur :Vends
    StyleBiere "1" o-- "1..*" Biere
    Brasserie : +String nomBrasserie
    Brasserie : +int anneeDeCreation
    Brasserie: +estOuvert()
    class Fournisseur{
      +String nomFournisseur
      +qteProduitsLivres()
    }
    class StyleBiere{
      +String nomStyle
      +nbreFabriquee()
    }
    class Vendeur{
      +String nomVendeur
      +bool offreGratuite
      +nbreDeProduitCommande()
    }
    class Biere{
      +String nomBiere
      +int prixDeVente
      +int ABV
      +produire()
    }
```