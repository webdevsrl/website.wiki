### Prima PR: aggiunta della struttura di base:

```
git checkout -b alberto/struttura-di-base
```


```html
<!DOCTYPE html>

<html>
  <head>
    <title>WEBDEV SRL</title>
  </head>

  <body>
    <header>
      <h1>WEBDEV SRL</h1>
      <p>Webdev experts!</p>
    </header>
  </body>
</html>
```

Andiamo su /index.html dal browser per vedere il risultato.

```
git commit -m 'Aggiunta struttura di base del sito'
git push
```

Andiamo su github, mergiamo la PR.
Andiamo su insights -> Network
Andiamo a vedere i commits su master e sul branch





github pages!!!!






## seconda PR: aggiunta dello stile

Torniamo su master

```
git checkout master
```

Prendiamo le ultime modifiche:

```
git pull
```

Creiamo il nuovo branch


```
git checkout -b alberto/aggiunta-stile
```


```html
<link rel="stylesheet" type="text/css" href="https://cdnjs.cloudflare.com/ajax/libs/normalize/8.0.0/normalize.min.css">
<link rel="stylesheet" type="text/css" href="stylesheets/main.css">
```

in stylesheets/main.css

```css
header,
section {
  overflow: hidden;
}

header {
  background-image: url('../images/header-background.jpg');
  background-size: cover;
  height: 100vh;
  text-align: center;
  color: #0D4E4C;
}
  header h1 {
    font-size: 5em;
    transform: rotate(-3deg);
  }
  header p {
    font-size: 2em;
  }


```

```
git commit -m 'Aggiunta stile'
```

```
git push
```

Mergiamo su GH







### terza PR aggiungiamo il team:


```
git checkout master
git checkout -b alberto/aggiunta-stile
```

```html
<section class="team">
  <h2>Our team</h2>

  <ul>
    <li>
      <div>
        <img src="images/profile.gif" alt="Your name">
        <h5>Your Name</h5>
      </div>
    </li>

    <li>
      <div>
        <img src="images/profile.gif" alt="Your name">
        <h5>Your Name</h5>
      </div>
    </li>
  </ul>
</section>
```


```css
.team {
  background: #E8DABF;
  color: #0D4E4C;
  text-align: center;
}
  .team ul {
    list-style: none;
    margin: 0;
  }
    .team ul li {
      float: left;
      padding: 40px;
    }
```

```
git commit -m 'Aggiunta stile'
```
