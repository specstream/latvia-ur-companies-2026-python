# Latvia UR Corporate Registry 2026 Python CLI

Zero dependency Python CLI and starter kit for querying the **latvia-ur-companies-2026** zero PII open dataset (400,095 live records on [SpecStream](https://specstream.ai/data/lv-company)).

## Live registry and dataset links

- Live full registry hub (400,095 records): [https://specstream.ai/data/lv-company](https://specstream.ai/data/lv-company)
- Interactive browser lookup tool: [https://specstream.ai/tools/baltic-company-lookup](https://specstream.ai/tools/baltic-company-lookup)
- Hugging Face 5,000 row sample: [https://huggingface.co/datasets/SpecStreamAI/latvia-ur-companies-2026](https://huggingface.co/datasets/SpecStreamAI/latvia-ur-companies-2026)
- Kaggle 5,000 row dataset: [https://www.kaggle.com/datasets/specstream/latvia-ur-companies-2026](https://www.kaggle.com/datasets/specstream/latvia-ur-companies-2026)
- Live API and MCP server ($2 free credit, no card required): [https://specstream.ai/signup?src=gh-latvia-ur-companies-2026](https://specstream.ai/signup?src=gh-latvia-ur-companies-2026)

## Usage

```bash
python3 query.py --limit 10
python3 query.py --search "keyword" --limit 20
```

## Live web data via SpecStream MCP

```bash
npx -y @specstream/mcp-server
```

## License

MIT
