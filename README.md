## Hi, I'm Andy 👋

**Senior Rails & AI Product Engineer** · Ruby on Rails since 2008 · remote with US and European teams since 2011 · UTC+8

I build and maintain Rails products and the production AI workflows inside them: structured outputs,
tool calls, retries, human review, evals and cost control. Real features, not one-off demos.

### What I do

- **Senior roles** — open to senior Rails and AI product engineering work
- **[Rails Maintenance & AI Integration](https://www.wangyaodi.com/rails-maintenance.html)** — support for existing Rails SaaS apps
- **[VibeCare](https://www.wangyaodi.com/vibecare.html)** — monthly care for AI-built and vibe-coded apps
- **[Accessibility Reviews & Fixes](https://www.wangyaodi.com/accessibility.html)** — so everyone can finish sign-up, checkout and key forms

### Open source

Most of my open source work is reliability work in the Ruby AI libraries my own products depend on:
cancellation and concurrent tools, MCP sessions, provider protocols, attachments, structured output,
tracing, evals and cost accounting — and making all of it behave inside a real Rails app. I fix these
upstream instead of patching around them, and write the tests that prove the fix.

I've worked on / helped maintain a number of open source projects such as:

- [RubyLLM](https://github.com/crmne/ruby_llm) — one Ruby API for OpenAI, Anthropic, Gemini and other providers, with Rails persistence built in
  - Propagating chat cancellation to child fibers and async tasks
  - Gemini long-decode continuity, native client toolset identity, video attachments
  - File listings, provider protocol and Rails storage fixes
- [ActiveAgent](https://github.com/activeagents/activeagent) — a Rails framework for building AI agents
  - Atomic run claiming, so a duplicate job can't execute a run twice
  - Evaluation replay and scoring fixes
  - RubyLLM 2.x support for usage, streaming and protocol options
- [MCP Ruby SDK](https://github.com/modelcontextprotocol/ruby-sdk) — the official Ruby SDK for Model Context Protocol servers and clients
  - Session termination and request cancellation ordering
- [Rails](https://github.com/rails/rails) — Active Record numericality parity and savepoint rollback fixes
- [React on Rails](https://github.com/shakacode/react_on_rails) — generator and dependency fixes, back when I was putting React into Rails 4 apps
- [Lewsnetter](https://github.com/bborn/lewsnetter), [Chatwoot](https://github.com/chatwoot/chatwoot),
  [Sure](https://github.com/we-promise/sure) and a handful of older gems — smaller reliability and MCP permission fixes

[Every merged pull request, project by project →](https://www.wangyaodi.com/oss.html)

The projects I maintain myself are the RubyLLM and Rails extensions I needed while shipping AI features:

- [rails_ai_admin](https://github.com/yorzi/rails_ai_admin) — a self-hosted admin engine for Rails with policy-checked CRUD, audit trails, and an optional RubyLLM assistant that prepares changes for review
- [ruby_llm-ag-ui](https://github.com/yorzi/ruby_llm-ag-ui) — runs RubyLLM chats as AG-UI agent runs over SSE, with approval interrupts, host-authorized resume, cancellation and reconnects
- [rubyllm-workbench](https://github.com/yorzi/rubyllm-workbench) — a local-first Rails app that turns RubyLLM calls into durable, inspectable runs: tools with approval, saved agents, retrieval, evals and media
- [openui-rails](https://github.com/yorzi/openui-rails) — Rails integration for OpenUI Lang: streaming interfaces whose actions the host app still authorizes
- [rails_tool_views](https://github.com/yorzi/rails_tool_views) — trusted Rails partials and ViewComponents as persistent, interactive tools, leaving auth with the host app
- [acts_as_favable](https://github.com/yorzi/acts_as_favable) — polymorphic favorites for Active Record models, published in 2010 and refreshed for current Rails

**Stack:** Rails 5–8 · Hotwire · Solid Queue · Sidekiq · RubyLLM · PostgreSQL · React & TypeScript · Kamal · Docker

Want to talk? Connect with me on [LinkedIn](https://www.linkedin.com/in/yorzi/) or [X](https://x.com/yorzi)!
