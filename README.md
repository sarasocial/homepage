*hello there!* this repository holds my personal website, which i've made using [eleventy](https://11ty.dev) and [sass](https://sass-lang.com/)—it's not particularly fancy, but i'm fairly happy with it! you can check it out for yourself at [**`saras.place`**](https://saras.place), if you'd like :)

## how it works

*(to be written!)*

### directories & paths

- [`_dist/`](/_dist/): the build output folder
- [`.internal/`](/.internal/): scripts and temp files
- [`.static/`](/.static/): files that are copied directly into the output folder post-build; good for stuff like a `.well-known` folder or a [netlify](https://www.netlify.com/) `_redirects` file
- [`assets/`](/assets/): badges, images, font files, etc
- [`code/`](/code/): self-explanatory!
- [`content/`](/code/): markdown files; each is an individual webpage
    - [`pages/`](/content/pages/): arbitrary folder for additional webpages
    - [`index.md`](/content/index.md): the website's home webpage
- [`data/`](/data/): data files (.json, really) used by 11ty when building
    - [`site/header.json`](/site/): data used to build the website's header
    - [`site/footer.json`](/site/): data used to build the website's footer; social links, 88x31 badges, etc

## running locally

if you want to run this website on your local machine, first ensure that you have [`npm`](https://www.npmjs.com/) installed. once that's done, simply do:

```
git clone https://github.com/sarasocial/homepage
cd homepage && npm install
```

and *voila*! from here, you can build it with `npm run build`, and serve it with `npm run serve`. while serving, you can view it locally at [`localhost:7272/`](http://localhost:7272/). have fun!

## changelog

*(to be written!)*