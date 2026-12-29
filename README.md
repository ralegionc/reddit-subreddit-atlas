# The Map of Reddit

Reddit is made up of many thousands of communities, called subreddits: one for cats, one for football, one for the programming language Rust. Can you draw a map of them?

I did, with **9,649** communities. The special thing about it: **the computer doesn't know what any of them is about.** It only knows who writes where.

![The map](output/atlas_dark.png)

## The idea

If many people write in both A and B, the two probably have something in common. That's all the program gets. No names, no topics, no texts.

And still it works. Sports ends up near sports. Communities in the same language lie together. Nobody told it to.

## How it works

**1. Collect.** My first try was to take a community and see who writes there. But 94% of the people I found that way appeared in just one place, and then they don't connect anything.

So I turned it around: take a **person** and see where they write. One request now brings 30 or 40 communities at once. In the end I had about 84,600 people.

**2. A large table.** One row for each community, one column for each person, and in it how often they wrote. It has far more zeros than anything else.

**3. Weigh.** Someone who writes in 500 communities says little about any one of them. A rare visitor says more. A formula called **BM25**, which search engines use too, takes care of that.

**4. Make it smaller.** The table has tens of thousands of columns. **SVD** squeezes it into far fewer, keeping the most important patterns. **UMAP** then turns that into two numbers: a place on the map.

## How sure is a place?

I draw the map many times, each time from slightly different data. If a community always lands in the same neighbourhood, I trust it. If it jumps around, I don't. This is called a **bootstrap**.

That helped me find a problem. At first I'd only collected people from the 1,000 largest communities. Anyone who only writes in small ones was missing. After I'd fixed it, the places became 26% more reliable.

## Try it yourself

Download the project and open [output/atlas.html](output/atlas.html) in your browser. You can zoom and search, and more names appear as you get closer.

Collecting the data again takes a long time. The steps are in the technical write-up. The scripts are here:

```bash
git clone https://github.com/ralegionc/reddit-subreddit-atlas
cd reddit-subreddit-atlas
pip install -r requirements.txt
```

## What it can't tell you

- **Near is meaningful, far isn't.** Neighbours have something in common. But "twice as far" doesn't mean "half as similar".
- **Up, down, left and right mean nothing.** You could turn the map.
- **It's a sample.** Small communities are placed using only 30 people or so.
- **Being close isn't the same as agreeing.** Two groups that argue with each other all the time end up side by side.

## Finding your way around the code

| File | What it does |
|---|---|
| `src/fetch_authors.py` | Finds people |
| `src/fetch_profiles.py` | Sees where they write |
| `src/build_atlas.py` | Turns the table into a map |
| `src/confidence.py` | Tests how reliable the places are |
| `src/render_html.py` | Makes the map you can zoom |

Start with `build_atlas.py`.

## Want the details?

The [technical write-up](docs/TECHNICAL.md) explains the sampling, and which communities moved over time.
