<a href="https://www.optionswise.app/en?utm_source=github&utm_medium=referral&utm_campaign=oneprompt_options&utm_content=profile_logo"><img src="https://raw.githubusercontent.com/OptionsWise/OptionsWise/main/mark.png" alt="OptionsWise" width="56" height="56"></a>

# OptionsWise

Research US options, turn a trading idea into editable rules, and test those rules on historical minute bars. Use the web app in English or Chinese, or run the Python project locally.

**[Try the AI options backtester ↗](https://www.optionswise.app/en/backtest?utm_source=github&utm_medium=referral&utm_campaign=oneprompt_options&utm_content=profile_builder_en)** · [中文策略回测 ↗](https://www.optionswise.app/zh/backtest?utm_source=github&utm_medium=referral&utm_campaign=oneprompt_options&utm_content=profile_builder_zh) · [OptionsWise website](https://www.optionswise.app/en?utm_source=github&utm_medium=referral&utm_campaign=oneprompt_options&utm_content=profile_home)

## What changes if you enter a minute later?

[**OnePrompt Options**](https://github.com/OptionsWise/oneprompt-options) lets you compare the same 0DTE contract at the signal, one minute later and three minutes later. Run the timing demo with Python 3.11+ and fictional prices. No API keys are needed for this example.

```sh
git clone https://github.com/OptionsWise/oneprompt-options.git
cd oneprompt-options
python run.py --demo
```

For multi-leg strategies, combine conditions such as VWAP, RSI and EMA, check how they are grouped, then inspect each simulated trade. The local project uses your own data access for historical runs and your own model for custom prompts.

[Local setup](https://github.com/OptionsWise/oneprompt-options#strategy-builder) · [中文使用说明](https://github.com/OptionsWise/oneprompt-options/blob/main/README.zh-CN.md)

## Explore the web app

| Task | Start here |
| --- | --- |
| Draft a strategy, edit the rules and review drawdown | [Strategy Builder](https://www.optionswise.app/en/backtest?utm_source=github&utm_medium=referral&utm_campaign=oneprompt_options&utm_content=profile_tools) |
| Ask a market question and see which data informed the answer | [Ask Wise](https://www.optionswise.app/en/ask-wise?utm_source=github&utm_medium=referral&utm_campaign=oneprompt_options&utm_content=profile_ask) |
| Compare option premiums and large off-exchange stock trades | [Options flow](https://www.optionswise.app/en/options-flow?utm_source=github&utm_medium=referral&utm_campaign=oneprompt_options&utm_content=profile_flow) · [Dark pool](https://www.optionswise.app/en/dark-pool?utm_source=github&utm_medium=referral&utm_campaign=oneprompt_options&utm_content=profile_dark) |

On the web, visitors can edit rules before signing up. A free account gets **one historical backtest** and **three shared AI uses** per rolling 24 hours. Ask Wise, strategy drafts and backtest explanations draw from that same AI allowance.

网页版支持中文描述策略、手动修改规则和 AI 解读回测。免费账号每滚动 24 小时可运行 1 次历史回测，另有 3 次 AI 额度，由 Ask Wise、策略生成和回测解读共用。

*For research and education. Simulated results can differ from live trading.*
