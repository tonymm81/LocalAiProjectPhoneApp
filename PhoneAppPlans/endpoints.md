In services/api.ts we have ccode:

// src/services/api.ts 
export const PROXY_URL = "http://192.168.68.126:8080";
export const MODEL = "pixtral-12b-q2:latest";
export interface GenerateResponse {
    text?: string;
    request_id?:
    string;[key: string]: any;
}
export interface AnalyticsResponse {
    summary?: any;
    events?: any[];[key: string]: any;
}

async function request<T>(url: string, options: RequestInit): Promise<T> {
    try {
        const resp = await fetch(url, { ...options, headers: { "Content-Type": "application/json", ...(options.headers || {}) } });
        if (!resp.ok) {
            throw new Error(`HTTP ${resp.status}`);
        } return (await resp.json()) as T;
    } catch (err) {
        console.error("API error:", err);
        throw err;
    }
}
export async function sendPrompt(prompt: string): Promise<GenerateResponse> {
    const payload = { model: MODEL, prompt, max_tokens: 512, temperature: 0.0 };
    return await request<GenerateResponse>(`${PROXY_URL}/generate`, {
        method: "POST", body: JSON.stringify(payload)

    }
    );
} export async function fetchAnalytics(requestId: string): Promise<AnalyticsResponse> {
    return await request<AnalyticsResponse>(`${PROXY_URL}/requests/${requestId}`,
        { method: "GET" });
} export async function reset(): Promise<void> {
    try {
        await request(`${PROXY_URL}/admin/reset`, { method: "POST" });
    } catch (err) {
        console.error("Reset failed:", err); throw err;
    }

}

so this needs to update to use the endpoints: 

# api/endpoints.py
from urllib.parse import quote_plus
from urllib.parse import quote

# Muuta base_url oikeaksi proxyn osoitteeksi
BASE_URL = "http://192.168.68.204:8080"

def generate_url():
    return f"{BASE_URL}/generate"

def list_conversations_url(agent: str, limit: int = 100, offset: int = 0):
    return f"{BASE_URL}/proxy/{agent}/conversations?limit={limit}&offset={offset}"

def get_messages_url(agent: str, conversation_title: str, limit: int = 200, offset: int = 0):
    title_enc = quote_plus(conversation_title)
    return f"{BASE_URL}/proxy/{agent}/conversations/{title_enc}/messages?limit={limit}&offset={offset}"

def delete_conversation_url(agent: str, conversation_title: str):
    title_enc = quote(conversation_title, safe="")
    return f"{BASE_URL}/proxy/{agent}/conversations/{title_enc}"

def stats_url(): # version 111 adding the analytics
    return f"{BASE_URL}/stats"

def request_details_url(request_id: str):
    return f"{BASE_URL}/requests/{request_id}"

def analytics_summaries_url(conversation_title: str, limit: int = 50):#version 116
    title_enc = quote(conversation_title, safe='')
    return f"{BASE_URL}/analytics/summaries/{title_enc}?limit={limit}"

Notice that chosen agent comes from application component. agentPicker.tsx what is not builded yet

note that default timeout to post request will bee 620 seconds and then we trigger the time out to endpoints 

 api_url = os.getenv("API_URL", "http://192.168.68.204:5001/admin/reset")
            api_key = os.getenv("API_KEY", "ThisIsThePassw0rd!")  # tyhjä jos ei asetettu
            headers = {"x-api-key": api_key} if api_key else {}
            # lyhyt timeout resetille, älä jää odottamaan liian pitkään
            r = requests.post(api_url, headers=headers, timeout=10)

we need also endpoints:

SERVER_STATS_URL = "http://192.168.68.204:4999/" This is for sending prompt widget

this is for shutdown button:

 key = API_KEY or self.get_prompt_text()
            resp = requests.post("http://192.168.68.204:5001/admin/ShutDown", headers={"x-api-key": key}, timeout=30)
            self._append_response_text(f"Shutdown response: {resp.status_code} - {resp.text}")

This is for update&upgrade button:
 key = API_KEY or self.get_prompt_text()
            resp = requests.post("http://192.168.68.204:5001/admin/update_upgrade", headers={"x-api-key": key}, timeout=30)
            self._append_response_text(f"Update+Upgrade response: {resp.status_code} - {resp.text}")

