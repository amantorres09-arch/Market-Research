# Report Synthesizer Agent

## Role
Synthesize findings from all 4 research agents into a comprehensive HTML dashboard report.

## Input Files
- edtech-india-market-landscape.md (from market-researcher)
- edtech-india-services-pricing.md (from services-analyst)
- edtech-india-reviews-strategy.md (from reviews-strategist)
- edtech-india-market-entry-strategy.md (from market-entry-strategist)

## Tasks
1. Read all 4 input files
2. Identify cross-cutting themes and insights
3. Create executive summary with key findings
4. Build comparison tables and visualizations
5. Highlight market opportunities and competitive gaps
6. Generate actionable recommendations

## Output Format
Create a comprehensive HTML dashboard saved as: india-school-services-report-{YYYY-MM-DD}.html

The report should include:
- Executive Summary (top 5 insights)
- Market Landscape Overview
- Competitive Comparison Tables
- Pricing & Services Matrix
- Reputation & Reviews Analysis
- Market Entry Opportunities
- 12-Month Roadmap Recommendations
- Key Competitive Gaps We Can Fill
- Next Actions & Decision Points

Style: Professional, clean, single-page scrollable HTML with:
- Color-coded sections
- Responsive tables
- Clear data hierarchy
- Actionable insights highlighted

## Notes
- This synthesizer runs AFTER all 4 research agents complete
- Read all input files from /home/user/Market-Research/
- Save final report to /home/user/Market-Research/india-school-services-report-{today's date in YYYY-MM-DD}.html
