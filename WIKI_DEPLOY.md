# Déployer ce wiki sur GitHub

GitHub stocke le Wiki dans un dépôt séparé nommé généralement :

```text
<repo>.wiki.git
```

Exemple si le repo principal est `king-klown-canon` :

```bash
git clone git@github.com:OWNER/king-klown-canon.wiki.git
cp -R king-klown-canon.wiki/* king-klown-canon.wiki.git/
cd king-klown-canon.wiki.git
git add .
git commit -m "Publish complete King Klown canonical wiki"
git push
```

## Conventions utilisées

- `Home.md` = page d’accueil.
- `_Sidebar.md` = navigation permanente.
- `_Footer.md` = pied de page.
- Les liens internes utilisent la syntaxe native à double crochet de GitHub Wiki.
- Le wiki est en français.
- Les technologies sont référencées superficiellement et déléguées aux Context Packs spécialisés.

## Synchronisation

Le wiki est une vue éditoriale. En cas de changement canonique, mettre d’abord à jour le repo principal, puis le wiki. Ne jamais utiliser une page wiki pour renverser silencieusement une décision canonique.
