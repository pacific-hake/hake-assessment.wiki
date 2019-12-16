Welcome to the hake-assessment wiki!

**Here's the fastest way to upgrade R and all it's packages. R is updated frequently**

My R is installed in **C:\R**

Rename **C:\R\library** to **C:\library-old**

Install new version of R over the old one (no need to remove old version if in the same path)

Copy everything in **C:\R\library-old** into the new **C:\R\library**

Delete **C:\R\library-old**

Open R and make sure you are running the new version:

```R.Version()```

Once satisfied it’s installed right, run this:

```update.packages(ask = FALSE)```

