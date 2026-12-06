This app is communicating in local host to my ai server. There is proxy server, what handles the prompt and answer routing between ai models and client app.

1. RN app should send and take api responses from localhost ai server.
2. My local host server agents are:
AGENT_DEFAULT_MODEL = {
    "pixatrail": "pixtral-12b-q2:latest",
    "ollama-dev": "phi_2_gguf:latest",
    "ollama-qwen": "qwen2.5:7b",
    "ollama-gemma": "gemma3:4b"
}
when user are in agent picker view, this choices there has to have.

3. Based on chosen agent. every logic like, what endpoint we are senging generate post or get data from proxyserver database.

examples from curl:
Qwen:
curl -v -X POST "http://192.168.68.204:8080/generate" \
  -H "Content-Type: application/json" \
  -d '{"agent":"ollama-qwen","action":"generate","prompt":"Hello QWEN, say hi?","model":"qwen2.5:7b","conversation_title":"MyTopic A","user_id":"tester"}'

curl -sS "http://192.168.68.204:8080/proxy/ollama-qwen/conversations?limit=100&offset=0" | jq .
curl -sS "http://192.168.68.204/proxy/ollama-qwen/conversations/MyTopic%20A/messages?limit=200&offset=0" | jq .
curl -v -X DELETE "http://192.168.68.204:8080/proxy/ollama-qwen/conversations/MyTopic%20A"

Phi agent:
curl -v -X POST "http://192.168.68.204:8080/generate"   -H "Content-Type: application/json"   -d '{"agent":"ollama-dev","action":"generate","prompt":"Hello dev agent, say a full sentence?","model":"phi_2_gguf:latest","conversation_title":"Conversation A"}'

curl -sS "http://192.168.68.204:8080/proxy/ollama-dev/conversations?limit=100&offset=0" | jq .
curl -sS "http://192.168.68.204:8080/proxy/ollama-dev/conversations/Conversation%20A/messages?limit=200&offset=0" | jq .
curl -v -X DELETE "http://127.0.0.1:8080/proxy/ollama-dev/conversations/Conversation%20A"

Pixatrail:
curl -v -X POST "http://192.168.68.204:8080/generate"   -H "Content-Type: application/json"   -d '{"agent":"pixatrail","action":"generate","prompt":"health check","model":"pixtral-12b-q2:latest","conversation_title":"smoke-test","user_id":"tester"}'

curl -sS "http://192.168.68.204:8080/proxy/pixatrail/conversations?limit=100&offset=0" | jq .
curl -sS "http://192.168.68.204:8080/proxy/pixatrail/conversations/Aamurutiini%3F/messages?limit=200&offset=0" | jq .
curl -v -X DELETE "http://192.168.68.204:8080/proxy/pixatrail/conversations/Aamurutiini%3F"

gemma:

curl -X POST http://192.168.68.204:8080/generate \
-H "Content-Type: application/json" \
-d '{
  "agent":"ollama-gemma",
  "action":"generate",
  "prompt":"Hello Gemma",
  "model":"gemma3:4b",
  "conversation_title":"GemmaTest",
  "user_id":"tester"
}'

curl "http://http://192.168.68.204:11442/agent/data"

curl "http://http://192.168.68.204:11442/agent/data/messages?conversation_title=test"

4. For now we dont need any text formatting so lets adust it later.

5. all app route is show on user path so check from there how app should route in different situations.
6. notice that app should wait a few minutes for ai model response but cancel button should be active.
7. Example responser from different endpoints port 8080:
@app.post("/generate")

 result = {
        "request_id": req_id,
        "model": model,
        "agent": agent,
        "conversation_title": conversation_title,
        "tokens": tokens,
        "latency_ms": int((end - start) * 1000),
        "text": full,
        "done": bool(done),
        "idle_timed_out": bool(idle_timed_out),
        "prompt_preview": (prompt[:500] + "...") if len(prompt) > 500 else prompt,
        "upstream_status": upstream_status,
        # expose local prompt id as conversation_id so UI can reference it if needed
        "conversation_id": local_prompt_id
    }

@app.get("/stats")
return {
        "total_requests": int(row[0] or 0),
        "avg_latency_ms": float(row[1]) if row[1] is not None else None,
        "total_tokens": int(row[2] or 0),
        "min_latency_ms": int(row[3]) if row[3] is not None else None,
        "max_latency_ms": int(row[4]) if row[4] is not None else None
    }

@app.get("/analytics/summaries/{conversation_title}") #version 114

 return {
        "conversation_title": conversation_title,
        "summaries": [
            {
                "id": r[0],
                "prompt_id": r[1],
                "user_intent": r[2],
                "llm_summary": r[3],
                "created_at": r[4],
                "conversation_title": r[5]
            }
            for r in rows
        ]
    }

8. example responses from 4999 route port (server stats)

@app.get("/")
def server_stats():

    return {
        **cached_system,

        "gpu": cached_gpu,

        "containers": cached_containers
    }

9. example from port 5001
@app.post("/admin/reset")
return {"status": "accepted", "request_id": request_id}

@app.post("/admin/ShutDown")#version 113
return {"status": "accepted", "request_id": request_id}

@app.post("/admin/update_upgrade")
return {"status": "accepted", "request_id": request_id}

10. app folders should be like:

src/

  components/
    ConversationsScreen
    AnalyticsScreen
    AgentsScreen
    ChoseAgentScreen
    choseConversationscreen
    deleteConversations
    ServerScreen

  services/
    ApiService
    AnalyticsService
    ServerMonitorService

  storage/
    AsyncStorageService

  hooks/
    useChat
    useAnalytics
    useServerStats

  Widgets/
    ServerStatsPopupWindow.tsx

  types/
    Conversation.ts
    ServerStats.ts
    Agent.ts

11. Analytics viev:

Analytics vie get data from two different endpoints:
@app.get("/analytics/summaries/{conversation_title}") and
@app.get("/stats") from port 8080