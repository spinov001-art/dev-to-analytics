# 📊 Dev.to Analytics

> Analyze your Dev.to article performance — views, reactions, best posting times.

## Quick Start

```python
import requests

API_KEY = "your-devto-api-key"
headers = {"api-key": API_KEY}

# Get all your articles
articles = requests.get("https://dev.to/api/articles/me?per_page=100", headers=headers).json()

# Sort by views
top = sorted(articles, key=lambda a: a.get("page_views_count", 0), reverse=True)

print("Your Top Articles:")
for a in top[:10]:
    print(f"  [{a['page_views_count']}v, {a['positive_reactions_count']}❤] {a['title'][:60]}")

# Analyze tags
from collections import Counter
tags = Counter()
for a in articles:
    for t in a.get("tag_list", []):
        tags[t] += a.get("page_views_count", 0)

print("\nBest Tags by Views:")
for tag, views in tags.most_common(10):
    print(f"  #{tag}: {views} views")
```

## Features
- Top articles by views/reactions
- Best performing tags
- Optimal posting times analysis
- Growth tracking over time

## Related
- [awesome-free-apis-2026](https://github.com/spinov001-art/awesome-free-apis-2026)
- [get-paid-writing-technical-articles](https://github.com/spinov001-art/get-paid-writing-technical-articles)

📫 **Spinov001@gmail.com** | [spinov001-art.github.io](https://spinov001-art.github.io)
