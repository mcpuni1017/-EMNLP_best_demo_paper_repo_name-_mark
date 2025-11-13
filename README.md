# EMNLP 2024 official website

This is the code for the official website for the 2024 Conference on Empirical Methods in Natural Language Processing (EMNLP 2024), based on the code for [NAACL-HLT 2021](https://github.com/naacl-org/naacl-2021-website/).

It's currently using the [Minimal Mistakes Jekyll Theme](https://mmistakes.github.io/minimal-mistakes/).

# Building Locally

## Using Ruby

1. Install bundler: `sudo gem install bundler`
2. Clone this repository and run `git submodule init` and `git submodule update`
3. Run `sudo bundle install`
4. Start the jekyll server: `bundle exec jekyll serve`
5. View at http://localhost:4000

## Using Docker

### Run and Go
```
docker run --rm --volume=$(pwd):/srv/jekyll -p 4000:4000 -it jekyll/jekyll jekyll serve --livereload
```

### Build and Reuse
Build image: `docker build -t emnlp/website .`
Run: `docker run --rm -p 4000:4000 -v $(pwd):/srv/jekyll emnlp/website`

# Forking for a New Conference

You may fork this repository directly. **IMPORTANT**: You will get all existing conference content and must modify/remove it before making your website public.

## Important Files

- `_pages/xxx.md` : Main page content
- `_data/navigation.xml` : Masthead and sidebar links
- `_data/authors.yml` : Blog post author information
- `_config.yml` : Website meta-information
- `_posts/*.md` : Blog posts
- `.github/CODEOWNERS` : GitHub usernames of website chairs
- `CNAME` : Delete this file (contains old domain)

## Domain Setup

DNS settings:
```
A   @   185.199.108.153
A   @   185.199.109.153
A   @   185.199.110.153
A   @   185.199.111.153
CNAME www   conference-domain.org
```

Set custom domain in GitHub repository settings.

# License

MIT License - Copyright (c) 2018 Association for Computational Linguistics.