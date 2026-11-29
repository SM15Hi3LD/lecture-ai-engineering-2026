# 第6回 解答

## 演習

<!-- [tool call] の行は、表示された行をそのまま貼り付けてください。終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 1 のツールの名前：
  - glossary_search_glossary
- STEP 2 の [tool call]：
  - [tool call]   glossary_search_glossary({'query': '3レベル'})
- STEP 3 の [tool call]：
  - [tool call]   fetch_fetch({'url': 'https://modelcontextprotocol.io/'})
- STEP 4 の [tool call]：
  - [tool call]   aws_aws___search_documentation({'topics': ['general'], 'search_phrase': 'Amazon S3 versioning overview'})
- 気づき・疑問：
  - 特になし

## 宿題

<!-- 基礎・実装・発展のどれか1つに取り組めば完了です。 -->

- 取り組んだレベル：実装
- やったこと：
  1. `make_quiz` を、`app/mcp_server.py` で公開．
  2. 引数が範囲外のとき（例：存在しない回）に、分かりやすいメッセージを `return` で返すようになっていることを確認
  3. 講義回数が範囲外になる質問をして、`--trace` で確認
  4. 引数が範囲外のとき（例：存在しない回）に、例外（`raise`）で返すように修正
  5. 講義回数が範囲外になる質問をして、`--trace` でモデルに渡る内容が `return` のときとどう違うか確認
- 結果：
  - 3の実行結果：
    ```
    [server] fetch: コマンドで起動（uvx mcp-server-fetch==2026.11.11 --no-readability-js）
    [server] aws: URL に接続（https://knowledge-mcp.global.api.aws）
    [model] gemini-3.5-flash-lite
    [tools] MCP サーバー（app/mcp_servers.json）
    第99回の講義や用語は用語集に登録されていないため、クイズを作成することができません。別の回（例えば第1回〜第15回など）を指定していただければ、対応するクイズを作成いたします！

    --- trace ---
    [tool call]   glossary_make_quiz({'lecture': 99})
    [tool return] glossary_make_quiz -> 第99回の用語が用語集にありません。…
    [usage] 入力 5,605 tokens / 出力 66 tokens / モデル応答 2 回
    ```
  - 5の実行結果：
    ```
    [server] glossary: コマンドで起動（uv run python -m app.mcp_server）
    [server] fetch: コマンドで起動（uvx mcp-server-fetch==2026.11.11 --no-readability-js）
    [server] aws: URL に接続（https://knowledge-mcp.global.api.aws）
    [model] gemini-3.5-flash-lite
    [tools] MCP サーバー（app/mcp_servers.json）
    [11/29/26 02:07:33] ERROR    Tool 'make_quiz' raised an unexpected exception                                                                    server.py:455
                                ╭────────────────────────────────────── Traceback (most recent call last) ───────────────────────────────────────╮              
                                │ /workspaces/lecture-ai-engineering-2026/.venv/lib/python3.12/site-packages/mcp/server/mcpserver/tools/base.py: │              
                                │ 179 in run                                                                                                     │              
                                │                                                                                                                │              
                                │   176 │   │   │   │   │   return self.fn_metadata.convert_result(resolved) if convert_result                   │              
                                │       else resolved                                                                                            │              
                                │   177 │   │   │   │   pass_directly |= resolved                                                                │              
                                │   178 │   │   │                                                                                                │              
                                │ ❱ 179 │   │   │   result = await self.fn_metadata.call_fn(self.fn, self.is_async, validated,                   │              
                                │       pass_directly)                                                                                           │              
                                │   180 │   │   │                                                                                                │              
                                │   181 │   │   │   # Registration rejects the annotated form of this combination; this covers                   │              
                                │   182 │   │   │   # a body that returns an InputRequiredResult without declaring it. It is                     │              
                                │                                                                                                                │              
                                │ /workspaces/lecture-ai-engineering-2026/.venv/lib/python3.12/site-packages/mcp/server/mcpserver/utilities/func │              
                                │ _metadata.py:164 in call_fn                                                                                    │              
                                │                                                                                                                │              
                                │   161 │   │   kwargs = arguments | (arguments_to_pass_directly or {})                                          │              
                                │   162 │   │   if fn_is_async:                                                                                  │              
                                │   163 │   │   │   return await fn(**kwargs)                                                                    │              
                                │ ❱ 164 │   │   return await anyio.to_thread.run_sync(functools.partial(fn, **kwargs))                           │              
                                │   165 │                                                                                                        │              
                                │   166 │   @deprecated(                                                                                         │              
                                │   167 │   │   "FuncMetadata.call_fn_with_arg_validation() is deprecated and will be removed in                 │              
                                │       3.0; "                                                                                                   │              
                                │                                                                                                                │              
                                │ /workspaces/lecture-ai-engineering-2026/.venv/lib/python3.12/site-packages/anyio/to_thread.py:65 in run_sync   │              
                                │                                                                                                                │              
                                │   62 │   │   │   stacklevel=2,                                                                                 │              
                                │   63 │   │   )                                                                                                 │              
                                │   64 │                                                                                                         │              
                                │ ❱ 65 │   return await get_async_backend().run_sync_in_worker_thread(                                           │              
                                │   66 │   │   func, args, abandon_on_cancel=abandon_on_cancel, limiter=limiter                                  │              
                                │   67 │   )                                                                                                     │              
                                │   68                                                                                                           │              
                                │                                                                                                                │              
                                │ /workspaces/lecture-ai-engineering-2026/.venv/lib/python3.12/site-packages/anyio/_backends/_asyncio.py:2706 in │              
                                │ run_sync_in_worker_thread                                                                                      │              
                                │                                                                                                                │              
                                │   2703 │   │   │   │   │   worker_scope = scope._parent_scope                                                  │              
                                │   2704 │   │   │   │                                                                                           │              
                                │   2705 │   │   │   │   worker.queue.put_nowait((context, func, args, future, worker_scope))                    │              
                                │ ❱ 2706 │   │   │   │   return await future                                                                     │              
                                │   2707 │                                                                                                       │              
                                │   2708 │   @classmethod                                                                                        │              
                                │   2709 │   def check_cancelled(cls) -> None:                                                                   │              
                                │                                                                                                                │              
                                │ /workspaces/lecture-ai-engineering-2026/.venv/lib/python3.12/site-packages/anyio/_backends/_asyncio.py:1100 in │              
                                │ run                                                                                                            │              
                                │                                                                                                                │              
                                │   1097 │   │   │   │   │   exception: BaseException | None = None                                              │              
                                │   1098 │   │   │   │   │   threadlocals.current_cancel_scope = cancel_scope                                    │              
                                │   1099 │   │   │   │   │   try:                                                                                │              
                                │ ❱ 1100 │   │   │   │   │   │   result = context.run(func, *args)                                               │              
                                │   1101 │   │   │   │   │   except BaseException as exc:                                                        │              
                                │   1102 │   │   │   │   │   │   exception = exc                                                                 │              
                                │   1103 │   │   │   │   │   finally:                                                                            │              
                                │                                                                                                                │              
                                │ /workspaces/lecture-ai-engineering-2026/app/tools.py:139 in make_quiz                                          │              
                                │                                                                                                                │              
                                │   136 │   """                                                                                                  │              
                                │   137 │   terms = [term for term in load_glossary() if term["lecture"] == lecture]                             │              
                                │   138 │   if not terms:                                                                                        │              
                                │ ❱ 139 │      raise ValueError(f"第{lecture}回の用語が用語集にありません。")                                    │              
                                │   140 #        return f"第{lecture}回の用語が用語集にありません。"                                             │              
                                │   141 │                                                                                                        │              
                                │   142 │   term = random.choice(terms)                                                                          │              
                                ╰────────────────────────────────────────────────────────────────────────────────────────────────────────────────╯              
                                ValueError: 第99回の用語が用語集にありません。                                                                                  
                                                                                                                                                                
                                The above exception was the direct cause of the following exception:                                                            
                                                                                                                                                                
                                ╭────────────────────────────────────── Traceback (most recent call last) ───────────────────────────────────────╮              
                                │ /workspaces/lecture-ai-engineering-2026/.venv/lib/python3.12/site-packages/mcp/server/mcpserver/server.py:442  │              
                                │ in _handle_call_tool                                                                                           │              
                                │                                                                                                                │              
                                │    439 │   ) -> CallToolResult | InputRequiredResult:                                                          │              
                                │    440 │   │   context = Context(request_context=ctx, mcp_server=self, input_params=params,                    │              
                                │        subscriptions=self._subscriptions)                                                                      │              
                                │    441 │   │   try:                                                                                            │              
                                │ ❱  442 │   │   │   return await self.call_tool(params.name, params.arguments or {}, context)                   │              
                                │    443 │   │   except MCPError:                                                                                │              
                                │    444 │   │   │   raise                                                                                       │              
                                │    445 │   │   except Exception as exc:                                                                        │              
                                │                                                                                                                │              
                                │ /workspaces/lecture-ai-engineering-2026/.venv/lib/python3.12/site-packages/mcp/server/mcpserver/server.py:548  │              
                                │ in call_tool                                                                                                   │              
                                │                                                                                                                │              
                                │    545 │   │   """                                                                                             │              
                                │    546 │   │   if context is None:                                                                             │              
                                │    547 │   │   │   context = Context(mcp_server=self, subscriptions=self._subscriptions)                       │              
                                │ ❱  548 │   │   return await self._tool_manager.call_tool(name, arguments, context,                             │              
                                │        convert_result=True)                                                                                    │              
                                │    549 │                                                                                                       │              
                                │    550 │   async def list_resources(self) -> list[MCPResource]:                                                │              
                                │    551 │   │   """List all available resources."""                                                             │              
                                │                                                                                                                │              
                                │ /workspaces/lecture-ai-engineering-2026/.venv/lib/python3.12/site-packages/mcp/server/mcpserver/tools/tool_man │              
                                │ ager.py:87 in call_tool                                                                                        │              
                                │                                                                                                                │              
                                │   84 │   │   if not tool:                                                                                      │              
                                │   85 │   │   │   raise ToolError(f"Unknown tool: {name}")                                                      │              
                                │   86 │   │                                                                                                     │              
                                │ ❱ 87 │   │   return await tool.run(arguments, context, convert_result=convert_result)                          │              
                                │   88                                                                                                           │              
                                │                                                                                                                │              
                                │ /workspaces/lecture-ai-engineering-2026/.venv/lib/python3.12/site-packages/mcp/server/mcpserver/tools/base.py: │              
                                │ 213 in run                                                                                                     │              
                                │                                                                                                                │              
                                │   210 │   │   │   raise ToolError(f"Error executing tool {self.name}: {exc}") from exc                         │              
                                │   211 │   │   except Exception as exc:                                                                         │              
                                │   212 │   │   │   # A crash: the exception's own text stays on the server.                                     │              
                                │ ❱ 213 │   │   │   raise UnexpectedToolError(f"Error executing tool {self.name}") from exc                      │              
                                │   214                                                                                                          │              
                                ╰────────────────────────────────────────────────────────────────────────────────────────────────────────────────╯              
                                UnexpectedToolError: Error executing tool make_quiz                                                                             
    申し訳ありません。第99回という回は設定されていないか、用語集に存在しないためクイズを作成することができません。

    現在、この講座（AIE2026）で用意されている講義回についてご質問や復習が必要な回がございましたら、対象の回番号を指定してお知らせください。

    --- trace ---
    [tool call]   glossary_make_quiz({'lecture': 99})
    [tool error]  glossary_make_quiz -> Error executing tool make_quiz
    [usage] 入力 5,606 tokens / 出力 86 tokens / モデル応答 2 回
    ```
- 気づき・疑問：
  - 例外にした場合，StackTraceが出力されるなど，公開すべきでない情報がユーザーに見えてしまうことに注意が必要であることを認識した．
  - 自作関数の場合`@server.tool()`を関数名の上に書く必要があるとのことだが，`make_quiz()`については`@server.tool()`をつけずとも機能した．両者の差異（`make_quiz()`で`@server.tool()`が不要な理由）を教えていただきたい．
