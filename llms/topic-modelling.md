# Topic modelling with embeddings <Badge type="tip" text="used" />

## The idea

Topic modelling finds the themes in a collection of texts without labels. The modern
recipe, popularized by BERTopic, has four steps:

1. **Embed** each text, so similar texts lie close together.
2. **Reduce** the vectors to a few dimensions with UMAP, keeping each text's neighbours close.
3. **Cluster** with HDBSCAN: dense groups become topics, the rest is noise. You set the
   smallest topic size, not the number of topics.
4. **Describe** each topic with c-TF-IDF keywords, and optionally let an LLM name it.

## Look-up

```python
from sklearn.cluster import HDBSCAN
from umap import UMAP

points = UMAP(n_neighbors=15, n_components=5, min_dist=0.0, metric="cosine",
              random_state=42).fit_transform(vectors)
labels = HDBSCAN(min_cluster_size=20).fit_predict(points)   # -1 = noise
```

- **`min_dist=0.0`** packs groups tightly: good for clustering, bad for plotting.
- **UMAP is random:** fix `random_state`, and compare settings over several seeds.
- **c-TF-IDF:** glue each topic's texts into one document and run TF-IDF across topics.
  Dropping words found in more than ~30% of all texts (`max_df=0.3`) replaces a stop-word list.
- **Centroids** in the original embedding space put a new text in its nearest topic.
- **Evaluate** with noise share, keyword diversity, and, if any exist, agreement with
  existing tags (purity). Compare purity with random topics of the same sizes.

## Where I used it

- [parliament-topics](https://github.com/jonastheiler/parliament-topics): about 53 topics in
  4,772 Motionen, with 24% noise. Policy purity was 0.905, against 0.30 for random topics.
  The seed alone moved it by up to 0.04, so each model was run with three seeds. Qwen3-1.7B
  named the 54 topics of the chosen run, with one call per topic, not per Motion.

## Sources

- Grootendorst (2022), [BERTopic: neural topic modeling with a class-based TF-IDF procedure](https://arxiv.org/abs/2203.05794)
- McInnes et al. (2018), [UMAP: uniform manifold approximation and projection](https://arxiv.org/abs/1802.03426)
- scikit-learn: [HDBSCAN](https://scikit-learn.org/stable/modules/clustering.html#hdbscan)
