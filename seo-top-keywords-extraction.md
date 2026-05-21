# SEO Top Keywords Extraction Skill

## Purpose
This skill helps identify and extract the best-performing keywords for which your website is receiving impressions and traffic in the top 20 SERP (Search Engine Results Page) positions. This data is crucial for understanding your current SEO performance and optimizing your content strategy.

## Overview
Extract high-value keywords from your Search Console or SEO analytics data to identify opportunities for improvement and content optimization. This skill focuses on keywords with strong impression data within the top 20 search results.

## How It Works

### Input Requirements
Provide your website's SEO performance data containing:
- **Keyword/Query**: The search term
- **Impressions**: Number of times your site appeared in search results
- **Average Position**: Current ranking position (1-100+)
- **Click-through Rate (CTR)**: Percentage of impressions that resulted in clicks
- **Traffic**: Number of clicks from that keyword

### Processing Steps

1. **Filter by Position**
   - Extract only keywords with average position ≤ 20 (top 20 SERP results)
   - This ensures focus on high-visibility keywords

2. **Rank by Impressions**
   - Sort keywords by impression count in descending order
   - Higher impressions = more visibility in search results

3. **Calculate Potential Score**
   - Formula: `(Impressions × CTR) / Position`
   - Identifies keywords with high potential for improvement

4. **Categorize Keywords**
   - **Quick Wins**: Top 20 positions with low CTR (easy to improve)
   - **Strong Performers**: High impressions + high CTR
   - **Growth Opportunities**: Good impressions with room to climb

5. **Generate Insights**
   - List keywords with actionable recommendations
   - Identify patterns and themes

## Output Format

### Top Keywords Summary
```
| Rank | Keyword | Position | Impressions | CTR | Clicks | Potential |
|------|---------|----------|-------------|-----|--------|-----------|
| 1 | [keyword] | [pos] | [imp] | [ctr]% | [clicks] | [score] |
```

### Categories

**🚀 Quick Wins (Highest Improvement Potential)**
- Keywords in top 10-20 positions with CTR < 5%
- Action: Improve meta descriptions, title tags, and snippet optimization

**⭐ Strong Performers (Already Optimized)**
- Keywords with high impressions AND high CTR
- Action: Create deeper content, build internal links, target related keywords

**📈 Growth Opportunities (Mid-tier Keywords)**
- Positions 15-20 with decent impressions
- Action: Update content depth, add FAQ sections, improve page speed

**🔍 Impression Leaders (Visibility)**
- Keywords with highest total impressions
- Action: Monitor rankings closely, maintain content freshness

## Analysis Questions to Answer

1. Which keywords have the highest impression volume?
2. Which keywords are in top 10 but have low CTR?
3. Which keywords show the most improvement potential?
4. What are the common themes among top-performing keywords?
5. Which keywords are losing position over time?
6. What content clusters should be created?

## Recommended Actions

### For Each Keyword Category:

**Top 5-10 Positions (High Priority)**
- Refine title tags and meta descriptions
- Add schema markup (FAQ, How-to, Product)
- Create supplementary content
- Build internal links strategically

**Positions 11-20 (Medium Priority)**
- Improve content comprehensiveness
- Add visual elements (images, videos)
- Optimize for featured snippets
- Enhance page experience signals

**Below Position 20 (Lower Priority)**
- Major content overhaul or recreation
- Consolidate with existing content
- Consider keyword removal vs. optimization

## Data Sources

- **Google Search Console**: Best source for impressions and click data
- **Ahrefs, SEMrush, Moz**: Competitive analysis and ranking tracking
- **Google Analytics**: Traffic quality and user behavior insights
- **Rank tracking tools**: Position history and trends

## Template for Data Collection

Export data with these columns:
```
Query | Impressions | Clicks | CTR | Avg. Position | Date Range
```

## Success Metrics

- **Benchmark**: Aim to increase CTR by 20-30% for keywords in positions 11-20
- **Target**: Move keywords from position 15-20 to top 10 within 90 days
- **Growth**: Maintain top 10 positions while expanding keyword coverage
- **Traffic**: 2-3x increase in organic traffic through keyword optimization

## Notes

- Data is typically available in Google Search Console (30-90 day windows)
- Position numbers fluctuate; use 30-day averages for accuracy
- Mobile vs. Desktop positions often differ; analyze separately if needed
- Seasonal keywords may show variations; compare year-over-year data
- Update analysis monthly to track progress and identify new opportunities

## Keywords to Ignore

- Brand name keywords (already owned)
- Navigational queries not generating clicks
- Irrelevant long-tail keywords with 1-2 impressions
- Keywords with CTR < 1% and position > 25 (likely low-quality traffic)

## Integration with Claude

To use this skill in Claude:

1. **Copy the skill content** into your Claude custom instructions or knowledge base
2. **Provide your SERP data** when asking Claude to analyze keywords
3. **Ask specific questions** like:
   - "Analyze my top 20 SERP keywords using this skill"
   - "Identify quick wins from my keyword data"
   - "What content should I create based on these keywords?"

---

**Last Updated**: 2026-05-21  
**Skill Version**: 1.0  
**Best For**: Monthly SEO performance reviews and keyword optimization planning
