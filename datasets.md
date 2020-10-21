## color of the student eyes


### Attempt 1:

```js
  app.get('/oogkleur', (req, res) => {
    const hexvalues = []

    for (let i of dataset) {
        if (!i.oogKleur.startsWith('#')) {
            i.oogKleur = `#${i.oogKleur}`
        }
        if (i.oogKleur.match( /[0-9A-Fa-f]{6}/g) && i.oogKleur.startsWith('#')) {
            if (i.oogKleur.startsWith('# ')) {
                i.oogKleur = i.oogKleur.replace(/\s/g,'') //s --> space //g --> replace globally
            }
            hexvalues.push(i.oogKleur)
        } else {
            console.log(`${i.oogKleur} is not a valid hexcolor`)
        }
    }
    console.log(hexvalues)
    return res.json(hexvalues)
  })


```

**Cons**

 - For loop
 - multiple if statements
 - hard to follow

So i've tried to make it better and more readable so I came up with:


### Attempt 2:

```js
app.get('/oogkleur', (req, res) => {
  const hexvalues = dataset
      .filter((hexvalue) => hexvalue.oogKleur.match(/[0-9A-Fa-f]{6}/g))
      .map((hexvalue) => {
        if (!hexvalue.oogKleur.startsWith('#')) { // Place a # for every string
          hexvalue.oogKleur = `#${hexvalue.oogKleur}`;
        }

        if (hexvalue.oogKleur.includes(' ')) { // detect space
          // eslint-disable-next-line max-len
          hexvalue.oogKleur = hexvalue.oogKleur.replace(/\s/g, ''); // s --> space //g --> replace globally
        }

        return hexvalue.oogKleur;
      });

  console.log(hexvalues);
  return res.json(hexvalues);
});

```

**Summary**

 - Filter provides me that I only get the values that match with the hex color code
 - Map instead of a for loop
 - If the current hex value doesnt have a # before it, it is added
 - If the hexcode contains a space remove that space so it is a failed color
 - return all values and make it in a json file


**Check check double check**
To make sure that everything should be fine as it should, i made a script in codepen to see if all the hex colors are valid, you can check this one out by yourself at the following link:

![codepen](https://raw.githubusercontent.com/wiki/RowinRuizendaal/functional-programming/assets/database-access.png)

[Codepen](https://codepen.io/ruizenr1/pen/NWrReLX)