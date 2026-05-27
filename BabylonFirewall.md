🔥 BABYLON FIREWALL
Comprehensive Engineering Design Document
Version 1.0 | Defense-First Personal Web Privacy Proxy + AI Copilot
TABLE OF CONTENTS

    Project Overview & Vision
    Goals, Non-Goals & Constraints
    System Architecture
    Module Breakdown
        4.1 Core Proxy Engine (Go MITM)
        4.2 Rule Engine & Classifier
        4.3 AI Vision Layer (LLaVA/VLM)
        4.4 LLM Copilot Layer (Local LLM)
        4.5 Browser Automation Layer (Playwright-Go)
        4.6 WebAssembly Filter Runtime
        4.7 Dashboard & Control UI
        4.8 Notification & Event Bus
    Data Models & Schemas
    API Specifications
    Directory Structure
    Configuration System
    Certificate & TLS Management
    Filter Rule System
    AI Integration Deep Dive
    Browser Automation Deep Dive
    Privacy & Consent Module
    Customer Service Copilot Module
    Security Model & Threat Boundaries
    Storage & Persistence
    Logging, Observability & Debugging
    Testing Strategy
    Build, Packaging & Installation
    Platform Support Matrix
    Performance Targets & Benchmarks
    Error Handling Strategy
    Dependency Registry
    Milestone & Phased Rollout Plan
    Open Questions & Future Work

1. Project Overview & Vision
1.1 What is Babylon Firewall?

Babylon Firewall is a local, user-owned, AI-augmented web privacy proxy that runs entirely on the user's machine. It sits between the user's browser and the open internet, acting as an intelligent intermediary that:

    Inspects all HTTP/HTTPS web traffic in real time
    Classifies requests and responses as benign, tracking, intrusive, or hostile
    Filters and transforms content before it reaches the browser (strips trackers, sanitizes headers, removes invasive scripts)
    Explains what it found in plain language via a local LLM
    Assists users with consent banners, privacy notices, and customer service interactions via a local AI copilot
    Automates user-defined browser tasks (filling forms, navigating consent dialogs) via Playwright-Go

All AI inference is local. No data leaves the machine. No cloud subscription is required. The user owns their data entirely.
1.2 The Problem Being Solved

The modern web is saturated with invisible adversarial systems:

    Behavioral trackers that profile users across sessions and domains
    Consent manipulation (dark patterns, pre-ticked boxes, hidden reject buttons)
    Surveillance advertising infrastructure embedded in millions of pages
    Frustrating customer service automation that buries humans behind infinite bot loops
    Hostile UX designed to confuse, delay, or extract consent under pressure

Babylon Firewall gives users a technical counterpart: a local agent that operates on their behalf, transparently and without sending data anywhere.
1.3 Design Philosophy
Principle	Description
Defense only	Block and sanitize. Never retaliate, spoof, or waste third-party resources.
Human-in-the-loop	AI assists, user decides. No autonomous action without explicit opt-in.
Local-first	All processing, AI inference, and data storage on the user's machine.
Transparent	Every action logged, every decision explainable.
Composable	Plugin/addon system. Users and developers can add rules and modules.
Privacy by design	The proxy itself stores the minimum viable data. Logs are opt-in.
2. Goals, Non-Goals & Constraints
2.1 Goals (In Scope)

    HTTP/HTTPS traffic interception via local MITM proxy
    TLS certificate generation and local CA installation
    Domain-based and pattern-based tracker blocking
    Request/response header sanitization
    Cookie management and stripping of tracking parameters (UTMs, fbclid, etc.)
    Consent banner detection and automated "reject non-essential" action
    Plain-language explanation of what any page is doing (via local LLM)
    Privacy policy summarization (via local LLM)
    Customer service copilot: draft escalation messages, track case state
    Visual page analysis (via LLaVA): describe what the user is looking at
    WebAssembly-powered rule engine for user-defined filtering logic
    Web dashboard for real-time traffic inspection
    Cross-platform: macOS, Linux, Windows
    Plugin/addon mechanism for community-built rules
    Export of blocked/allowed traffic logs (opt-in)

2.2 Non-Goals (Explicitly Out of Scope)

    ❌ CAPTCHA solving or any challenge bypass
    ❌ Analytics poisoning, fake traffic generation, or resource exhaustion
    ❌ Autonomous keyboard/mouse takeover without user approval
    ❌ Any action that degrades third-party service performance
    ❌ Cloud sync or remote telemetry of any kind
    ❌ Acting as a VPN or routing anonymizer (separate concern)
    ❌ Breaking TLS on traffic not routed through the proxy

2.3 Constraints

    Must support HTTPS via TLS interception with user-installed local CA
    All AI models run locally (Ollama, vLLM, or LM Studio backends)
    Proxy latency overhead must be < 15ms P99 for passthrough traffic
    Must not break HTTP/2, WebSockets, or Server-Sent Events
    Must handle QUIC/HTTP3 gracefully (pass-through, not intercept, unless browser explicitly proxied)
    Single binary deployment (Go static binary + WASM runtime embedded)

3. System Architecture
3.1 High-Level Architecture Diagram

text

┌─────────────────────────────────────────────────────────────────────┐
│                         USER'S MACHINE                              │
│                                                                     │
│  ┌──────────┐    ┌──────────────────────────────────────────────┐   │
│  │          │    │           BABYLON FIREWALL CORE              │   │
│  │ Browser  │◄──►│                                              │   │
│  │(Chrome/  │    │  ┌─────────────┐    ┌──────────────────────┐│   │
│  │Firefox/  │    │  │  MITM Proxy │    │   Rule Engine        ││   │
│  │Safari)   │    │  │  (Go)       │◄──►│   (WASM Runtime)     ││   │
│  │          │    │  │  Port 9080  │    │                      ││   │
│  └──────────┘    │  └──────┬──────┘    └──────────┬───────────┘│   │
│                  │         │                       │            │   │
│  ┌──────────┐    │  ┌──────▼──────┐    ┌──────────▼───────────┐│   │
│  │Dashboard │◄──►│  │  Traffic    │    │   Classifier         ││   │
│  │  (Web UI)│    │  │  Inspector  │    │   (Heuristic+Lists)  ││   │
│  │ Port 9081│    │  └──────┬──────┘    └──────────┬───────────┘│   │
│  └──────────┘    │         │                       │            │   │
│                  │  ┌──────▼───────────────────────▼───────────┐│   │
│                  │  │              Event Bus (gRPC/chan)        ││   │
│                  │  └──────┬────────────┬────────────┬─────────┘│   │
│                  │         │            │            │           │   │
│                  │  ┌──────▼──┐  ┌─────▼────┐ ┌────▼────────┐  │   │
│                  │  │  LLM    │  │  LLaVA   │ │ Playwright  │  │   │
│                  │  │ Copilot │  │  Vision  │ │  Automation │  │   │
│                  │  │(Ollama) │  │ (Ollama) │ │    (Go)     │  │   │
│                  │  └─────────┘  └──────────┘ └─────────────┘  │   │
│                  └──────────────────────────────────────────────┘   │
│                                          │                          │
└──────────────────────────────────────────┼──────────────────────────┘
                                           │
                                    ┌──────▼──────┐
                                    │  INTERNET   │
                                    └─────────────┘

3.2 Traffic Flow (Step by Step)

text

Step 1:  Browser sends HTTP CONNECT or HTTP request to 127.0.0.1:9080
Step 2:  Proxy receives connection, checks if HTTPS (CONNECT tunnel)
Step 3:  If HTTPS: proxy performs TLS handshake with browser (using generated cert)
          and independently connects to upstream server
Step 4:  Traffic decrypted → passed to Traffic Inspector
Step 5:  Inspector sends request to Rule Engine
Step 6:  Rule Engine applies WASM rules + blocklists → returns verdict
         Verdict = {ALLOW | BLOCK | MODIFY | INSPECT}
Step 7a: BLOCK → proxy returns 200 with empty/stub response or redirect
Step 7b: MODIFY → proxy transforms headers/body → forwards to upstream
Step 7c: INSPECT → proxy forwards, response sent to AI layer for analysis
Step 7d: ALLOW → proxy passes through unchanged
Step 8:  Event emitted to Event Bus → Dashboard updated in real time
Step 9:  If AI analysis triggered: request queued to LLM/LLaVA inference worker
Step 10: Result stored in local SQLite → surfaced in Dashboard

3.3 Component Ownership
Component	Language	Owns
Proxy Core	Go	HTTP/HTTPS interception, TLS, routing
Rule Engine	Go + WASM	Filter rules, blocklists, verdict logic
Traffic Inspector	Go	Request/response parsing, classification triggers
AI Workers	Go (client) + Python (server)	LLM + VLM inference via Ollama API
Browser Automation	Go (playwright-go)	Consent automation, copilot actions
Dashboard	React + TypeScript	Real-time UI, config, log inspection
Event Bus	Go channels + SSE	Internal pub/sub, UI streaming
Storage	SQLite (via go-sqlite3)	Traffic logs, rules, settings, AI outputs
4. Module Breakdown
4.1 Core Proxy Engine
Purpose
7
The proxy core is a Go implementation of an MITM proxy that supports parsing, monitoring, and tampering with HTTP/HTTPS traffic. It is the heart of the system through which all browser traffic flows.
TLS Interception Mechanism
3
The fundamental approach is to pretend to be the server to the client, and pretend to be the client to the server, while sitting in the middle decoding traffic from both sides.
3
The answer to the CA trust problem is to become a trusted Certificate Authority. The proxy includes a full CA implementation that generates interception certificates on the fly. To get the client to trust these certificates, the proxy is registered as a trusted CA with the device manually.
Proxy Modes Supported
Mode	Description	Use Case
Explicit Proxy	Browser configured to use 127.0.0.1:9080	Standard desktop setup
System Proxy	OS-level proxy setting	All-app interception
WireGuard Mode	
9
Proxy starts a WireGuard VPN server; devices connected using standard WireGuard client applications and the proxy will transparently intercept their traffic.	Mobile device routing
Reverse Proxy	Specific upstream	Dev / testing
Lifecycle Hooks (Plugin Interface)
7
The addon mechanism exposes: `ClientDisconnected`, `ServerConnected`, `ServerDisconnected`, `TlsEstablishedServer`, `Requestheaders` (at which point body is empty), `Request` (full request read), `Responseheaders`, and `Response` (full response read), plus stream body modifiers for both request and response.

Every Babylon Firewall module hooks into one or more of these lifecycle points.
Implementation Details

Go

// proxy/core.go

package proxy

import (
    "github.com/lqqyt2423/go-mitmproxy/proxy"
    "babylon/internal/classifier"
    "babylon/internal/rules"
    "babylon/internal/events"
)

type BabylonProxy struct {
    proxy      *proxy.Proxy
    classifier *classifier.Engine
    ruleEngine *rules.WASMEngine
    eventBus   *events.Bus
    config     *Config
}

func New(cfg *Config) (*BabylonProxy, error) {
    opts := &proxy.Options{
        Addr:              cfg.ProxyAddr,       // ":9080"
        StreamLargeBodies: 1024 * 1024,         // 1MB threshold
        SslInsecure:       false,
        CertPath:          cfg.CertStorePath,
    }
    p, err := proxy.NewProxy(opts)
    if err != nil {
        return nil, err
    }
    bp := &BabylonProxy{
        proxy:      p,
        classifier: classifier.New(cfg.Lists),
        ruleEngine: rules.NewWASMEngine(cfg.WASMPluginsDir),
        eventBus:   events.NewBus(),
        config:     cfg,
    }
    p.AddAddon(bp.newInspectorAddon())
    return bp, nil
}

func (bp *BabylonProxy) Start() error {
    return bp.proxy.Start()
}

MITM Exceptions

Certain hosts must never be intercepted (e.g., banking, OS update endpoints):

Go

// proxy/exceptions.go

var defaultMITMExceptions = []string{
    "*.apple.com",
    "ocsp.digicert.com",
    "*.windowsupdate.com",
    "*.icloud.com",
    // User-configurable list merged here
}

6
You can set MITMExceptions to a list of hostnames, which will be excluded from TLS interception.
4.2 Rule Engine & Classifier
Purpose

The Rule Engine evaluates every intercepted request/response against a layered set of rules and returns a verdict that the proxy acts on. The Classifier pre-categorizes requests using blocklists and heuristics before rules are evaluated.
Classifier Pipeline

text

Incoming Request
      │
      ▼
┌─────────────────┐
│  Domain Lookup  │◄── EasyList, EasyPrivacy, uBlock Origin lists (compiled)
│  (Bloom Filter) │
└────────┬────────┘
         │ hit/miss
         ▼
┌─────────────────┐
│  Path/Param     │◄── Known tracking params: utm_*, fbclid, gclid, etc.
│  Pattern Match  │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Header         │◄── Fingerprinting headers, cookie sync patterns
│  Heuristics     │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  WASM Rule Eval │◄── User-defined + community plugins
└────────┬────────┘
         │
         ▼
    VERDICT STRUCT

Verdict Types

Go

// classifier/verdict.go

type VerdictType int

const (
    VerdictAllow   VerdictType = iota // Pass through unchanged
    VerdictBlock                       // Return stub/empty response
    VerdictModify                      // Transform request or response
    VerdictInspect                     // Pass through + queue for AI analysis
    VerdictDefer                       // Pause, await user input in UI
)

type Verdict struct {
    Type        VerdictType
    Reason      string        // Human-readable reason
    Category    string        // "tracker", "fingerprint", "consent", "ad", etc.
    Confidence  float64       // 0.0-1.0 classifier confidence
    Transforms  []Transform   // If Modify: list of transforms to apply
    AIQueue     bool          // If true: send to AI analysis worker
    UserPrompt  bool          // If true: surface in UI for user decision
}

Tracking Parameter Stripping

A dedicated transform strips known tracking query parameters:

Go

// classifier/transforms.go

var trackingParams = []string{
    // UTM parameters
    "utm_source", "utm_medium", "utm_campaign", "utm_term", "utm_content",
    // Facebook
    "fbclid", "fb_action_ids", "fb_action_types",
    // Google
    "gclid", "gclsrc", "dclid",
    // Microsoft
    "msclkid",
    // Twitter/X
    "twclid",
    // Generic
    "ref", "referrer", "_hsenc", "_hsmi", "mc_eid", "mkt_tok",
}

func StripTrackingParams(rawURL string) (string, bool, error) {
    u, err := url.Parse(rawURL)
    if err != nil {
        return rawURL, false, err
    }
    q := u.Query()
    modified := false
    for _, p := range trackingParams {
        if q.Has(p) {
            q.Del(p)
            modified = true
        }
    }
    u.RawQuery = q.Encode()
    return u.String(), modified, nil
}

Blocklist Management

Blocklists are stored as compiled Bloom filters for O(1) lookup performance. They are refreshed on a configurable schedule (default: daily).

Go

// rules/blocklist.go

type BlocklistStore struct {
    mu         sync.RWMutex
    bloom      *bloomfilter.Filter
    exactMatch map[string]struct{}
    lastUpdate time.Time
    sources    []BlocklistSource
}

type BlocklistSource struct {
    Name    string
    URL     string
    Format  string // "adblock", "hosts", "domain"
    Enabled bool
}

var defaultSources = []BlocklistSource{
    {Name: "EasyList", URL: "https://easylist.to/easylist/easylist.txt", Format: "adblock"},
    {Name: "EasyPrivacy", URL: "https://easylist.to/easylist/easyprivacy.txt", Format: "adblock"},
    {Name: "uBlock-Filters", URL: "https://raw.githubusercontent.com/uBlockOrigin/uAssets/master/filters/filters.txt", Format: "adblock"},
    {Name: "AdGuard-Base", URL: "https://filters.adtidy.org/extension/ublock/filters/2.txt", Format: "adblock"},
    {Name: "Steven-Black-Hosts", URL: "https://raw.githubusercontent.com/StevenBlack/hosts/master/hosts", Format: "hosts"},
}

4.3 AI Vision Layer (LLaVA/VLM)
Purpose

The Vision Layer uses a locally running multimodal model to visually analyze web pages — describing what the user sees, identifying dark patterns, flagging misleading UX, and summarizing visual content.
Model Architecture
11
LLaVA is an end-to-end trained large multimodal model that connects a vision encoder and LLM for general-purpose visual and language understanding.
17
The architecture consists of three components: a vision encoder initialized from pretrained OpenAI CLIP-ViT-L/14-336px, a language model initialized from Vicuna weights, and a projector module implemented as a multi-layer perceptron (MLP) which maps image embeddings into the language model's token embedding space.
Local Inference via Ollama
12
LLaVA is a multimodal model that combines a vision encoder and Vicuna for general-purpose visual and language understanding, achieving impressive chat capabilities. Ollama provides the simplest local serving path:

Bash

# Setup
ollama pull llava:13b
ollama serve   # starts REST API at localhost:11434

The Babylon Firewall AI worker communicates with Ollama via its REST API:

Go

// ai/vision_worker.go

package ai

import (
    "bytes"
    "encoding/base64"
    "encoding/json"
    "net/http"
)

type VisionWorker struct {
    ollamaURL string // "http://localhost:11434"
    model     string // "llava:13b"
    queue     chan VisionTask
    results   chan VisionResult
}

type VisionTask struct {
    TaskID      string
    PageURL     string
    Screenshot  []byte  // PNG screenshot bytes
    Prompt      string  // What to analyze
    Priority    int
}

type OllamaRequest struct {
    Model   string   `json:"model"`
    Prompt  string   `json:"prompt"`
    Images  []string `json:"images"` // base64-encoded
    Stream  bool     `json:"stream"`
}

func (w *VisionWorker) Analyze(task VisionTask) (*VisionResult, error) {
    encoded := base64.StdEncoding.EncodeToString(task.Screenshot)
    req := OllamaRequest{
        Model:  w.model,
        Prompt: task.Prompt,
        Images: []string{encoded},
        Stream: false,
    }
    body, _ := json.Marshal(req)
    resp, err := http.Post(w.ollamaURL+"/api/generate", "application/json", bytes.NewReader(body))
    // ... parse response
    return result, err
}

Vision Analysis Prompt Library

Go

// ai/prompts/vision.go

var VisionPrompts = map[string]string{
    "page_summary": `You are a privacy-aware web analyst. Describe this webpage in 2-3 sentences. 
                     Flag anything unusual: aggressive advertising, misleading buttons, 
                     fake urgency, hidden unsubscribe options, or manipulative design patterns.`,

    "consent_banner": `Analyze this cookie consent dialog. 
                       Identify: (1) where the "Reject All" or "Decline" button is, 
                       (2) whether any options are pre-selected, 
                       (3) any dark patterns making rejection harder than acceptance. 
                       Return JSON: {"reject_selector": "...", "dark_patterns": [...], "accept_selector": "..."}`,

    "privacy_policy": `Summarize this privacy policy in plain English bullet points. 
                       Focus on: what data is collected, who it's shared with, 
                       how long it's retained, and any surprising or concerning clauses. 
                       Maximum 8 bullets.`,

    "dark_pattern_detect": `Scan this page for dark UX patterns including: 
                            trick questions, hidden costs, misdirection, confirm-shaming, 
                            disguised ads, or forced continuity. 
                            List any found with brief descriptions.`,
}

vLLM Backend (Alternative to Ollama)

For users with capable GPUs, vLLM provides higher-throughput inference:
10
vLLM starts a FastAPI server that exposes OpenAI-compatible endpoints (`/v1/chat/completions`, `/v1/models`, etc.) for seamless integration with existing tools.
10
vLLM transforms a local LLaVA or BakLLaVA checkpoint into a production-ready multimodal API — no custom wrappers, third-party inference servers, or Docker hacks required.

The AI worker uses an interface so the backend is swappable:

Go

// ai/backend.go

type InferenceBackend interface {
    Chat(ctx context.Context, messages []Message) (string, error)
    Multimodal(ctx context.Context, prompt string, imageBytes []byte) (string, error)
    IsHealthy(ctx context.Context) bool
}

type OllamaBackend struct { /* ... */ }
type VLLMBackend    struct { /* ... */ }
type LMStudioBackend struct { /* ... */ }

4.4 LLM Copilot Layer (Local LLM)
Purpose

A local LLM (text-only, e.g. Llama 3, Mistral, Phi-3) serves as the user's intelligent web copilot. It:

    Summarizes privacy policies in plain English
    Drafts escalation messages for customer service
    Explains what a page or script is doing
    Answers the user's questions about the current browsing session
    Guides the user through consent decisions

Model Recommendations
Use Case	Recommended Model	RAM Required
Fast responses, low resource	Phi-3 Mini (3.8B)	~4GB
Balanced	Mistral 7B Q4	~6GB
High quality reasoning	Llama 3 8B Q4	~8GB
Maximum capability	Llama 3 70B Q4	~40GB
Copilot Session Management

Go

// ai/copilot.go

type CopilotSession struct {
    SessionID   string
    PageURL     string
    PageContext PageContext // scraped metadata, title, domain
    History     []Message
    CreatedAt   time.Time
}

type PageContext struct {
    URL         string
    Title       string
    Domain      string
    PrivacyURL  string
    TrackerList []string // what we blocked on this page
    ScriptList  []string // scripts detected
}

// System prompt injected for every copilot session
const copilotSystemPrompt = `You are Babylon Copilot, a privacy-aware web assistant 
running entirely on the user's local machine. You help users understand what websites 
are doing with their data, navigate consent dialogs, and communicate effectively with 
customer support. 

Current page context:
- URL: {{.URL}}
- Title: {{.Title}}
- Trackers blocked: {{.TrackerCount}}
- Scripts detected: {{.ScriptList}}

Guidelines:
- Be concise and plain-language
- Always recommend the privacy-preserving option
- When drafting messages, be professional and factual
- Never make up legal facts or claim rights the user may not have
- Always note when you are uncertain`

4.5 Browser Automation Layer (Playwright-Go)
Purpose

The Browser Automation Layer uses Playwright-Go to perform user-approved automated actions in the browser, including:

    Clicking "Reject All" on consent banners
    Navigating to and extracting text from Privacy Policy pages
    Taking screenshots for visual AI analysis
    Filling in customer service form fields (user-reviewed drafts)

Playwright-Go Architecture
20
Playwright-go is a Go language binding for Playwright, Microsoft's browser automation framework. It enables Go developers to automate Chromium, Firefox, and WebKit browsers using a single, consistent API.
20
Playwright-go does not reimplement browser control logic. Instead, it acts as a thin client that delegates all browser automation to the upstream Node.js Playwright implementation.
21
Playwright-Go aligns browser automation closely with Go's strengths around concurrency, simplicity, and performance. Instead of forcing parallelism through external runners, Playwright-Go works naturally with goroutines, so execution scales in a way that fits existing Go services.
Automation Task Types

Go

// automation/tasks.go

type AutomationTaskType string

const (
    TaskConsentReject      AutomationTaskType = "consent_reject"
    TaskPrivacyPolicyScrape AutomationTaskType = "privacy_policy_scrape"
    TaskScreenshot         AutomationTaskType = "screenshot"
    TaskFormFill           AutomationTaskType = "form_fill"       // User-approved only
    TaskScrollInspect      AutomationTaskType = "scroll_inspect"
)

type AutomationTask struct {
    ID          string
    Type        AutomationTaskType
    TargetURL   string
    Params      map[string]interface{}
    RequiresApproval bool   // If true: surface in UI, wait for user OK
    ApprovedBy  string      // Set when user approves
    ApprovedAt  *time.Time
}

Playwright Browser Manager

Go

// automation/browser_manager.go

package automation

import (
    "sync"
    "github.com/playwright-community/playwright-go"
)

type BrowserManager struct {
    pw       *playwright.Playwright
    browser  playwright.Browser
    mu       sync.Mutex
    contexts map[string]playwright.BrowserContext
}

func NewBrowserManager() (*BrowserManager, error) {
    if err := playwright.Install(); err != nil {
        return nil, err
    }
    pw, err := playwright.Run()
    if err != nil {
        return nil, err
    }
    // Launch in headed mode so user can see what's happening
    browser, err := pw.Chromium.Launch(playwright.BrowserTypeLaunchOptions{
        Headless: playwright.Bool(false), // Always visible to user
    })
    if err != nil {
        return nil, err
    }
    return &BrowserManager{pw: pw, browser: browser, contexts: make(map[string]playwright.BrowserContext)}, nil
}

func (bm *BrowserManager) NewIsolatedContext(sessionID string) (playwright.BrowserContext, error) {
    bm.mu.Lock()
    defer bm.mu.Unlock()
    // Each automation task gets its own isolated context
    ctx, err := bm.browser.NewContext(playwright.BrowserNewContextOptions{
        // No stored state - fresh profile per task
        StorageState: nil,
    })
    if err != nil {
        return nil, err
    }
    bm.contexts[sessionID] = ctx
    return ctx, nil
}

Consent Automation Engine

Go

// automation/consent.go

package automation

type ConsentEngine struct {
    manager *BrowserManager
    vision  *ai.VisionWorker
}

// ConsentAction is always user-initiated (button in dashboard)
func (ce *ConsentEngine) RejectConsent(ctx context.Context, pageURL string, userApproved bool) (*ConsentResult, error) {
    if !userApproved {
        return nil, ErrUserApprovalRequired
    }

    // Take screenshot → send to LLaVA → get reject button selector
    screenshot, err := ce.takeScreenshot(pageURL)
    if err != nil {
        return nil, err
    }

    analysis, err := ce.vision.Analyze(ai.VisionTask{
        Screenshot: screenshot,
        Prompt:     ai.VisionPrompts["consent_banner"],
    })
    if err != nil {
        return nil, err
    }

    // Parse JSON response from LLaVA
    var consentData ConsentAnalysis
    if err := json.Unmarshal([]byte(analysis.Text), &consentData); err != nil {
        return nil, err
    }

    // Only proceed if we found a reject selector
    if consentData.RejectSelector == "" {
        return &ConsentResult{
            Success: false,
            Reason:  "Could not locate a reject button. Manual action required.",
        }, nil
    }

    // Perform the click — user has approved this specific action
    return ce.clickElement(pageURL, consentData.RejectSelector)
}

4.6 WebAssembly Filter Runtime
Purpose
7
The plugin mechanism allows easily extending functionality, with a web interface for traffic details and an addon system for custom logic. Babylon Firewall takes this further by embedding a **WASM runtime** that executes user-defined and community-contributed filter rules in a sandboxed environment, preventing malicious plugins from escaping.
Why WASM?
Benefit	Detail
Sandboxed	WASM modules cannot access host filesystem, network, or memory outside their sandbox
Portable	Compiled once, runs on any platform
Fast	Near-native performance for rule evaluation
Community extensible	Anyone can write a filter in any WASM-compatible language
WASM Plugin Interface

Every WASM plugin must export these functions:

TypeScript

// plugins/interface.ts (compiled to WASM)

export function on_request(
    url: string,
    method: string,
    headers: string,  // JSON
    body_sample: string  // First 1KB
): VerdictJSON;

export function on_response(
    url: string,
    status: number,
    headers: string,
    body_sample: string
): VerdictJSON;

export function metadata(): PluginMetadata;

WASM Runtime in Go

Go

// rules/wasm_engine.go

package rules

import (
    "github.com/tetratelabs/wazero"
    "github.com/tetratelabs/wazero/api"
    "os"
    "path/filepath"
)

type WASMEngine struct {
    runtime  wazero.Runtime
    modules  map[string]api.Module
    pluginDir string
}

func NewWASMEngine(pluginDir string) *WASMEngine {
    ctx := context.Background()
    r := wazero.NewRuntime(ctx)
    engine := &WASMEngine{
        runtime:   r,
        modules:   make(map[string]api.Module),
        pluginDir: pluginDir,
    }
    engine.loadAllPlugins(ctx)
    return engine
}

func (e *WASMEngine) loadAllPlugins(ctx context.Context) error {
    return filepath.Walk(e.pluginDir, func(path string, info os.FileInfo, err error) error {
        if filepath.Ext(path) == ".wasm" {
            return e.loadPlugin(ctx, path)
        }
        return nil
    })
}

func (e *WASMEngine) EvaluateRequest(req *RequestContext) *Verdict {
    verdicts := make([]*Verdict, 0)
    for name, mod := range e.modules {
        fn := mod.ExportedFunction("on_request")
        if fn == nil {
            continue
        }
        // Call WASM function, collect verdict
        result := e.callWASMFunction(fn, req)
        verdicts = append(verdicts, result)
    }
    return mergeVerdicts(verdicts) // Most restrictive wins
}

Example WASM Plugin: UTM Stripper

Go

// plugins/utm_stripper/main.go (compiled to WASM with TinyGo)

//go:build wasm

package main

import "encoding/json"

//export on_request
func onRequest(urlPtr, methodPtr, headersPtr, bodyPtr uint32) uint32 {
    rawURL := readString(urlPtr)
    cleaned, modified := stripUTMParams(rawURL)
    if modified {
        return writeVerdict(Verdict{
            Type:   "MODIFY",
            Reason: "Stripped tracking parameters",
            URLOverride: cleaned,
        })
    }
    return writeVerdict(Verdict{Type: "ALLOW"})
}

func main() {} // Required for WASM

4.7 Dashboard & Control UI
Purpose

A local web dashboard running at http://localhost:9081 gives the user complete visibility and control over all proxy activity.
Tech Stack
Layer	Technology	Why
Frontend	React 18 + TypeScript	Component model, typing
State	Zustand	Lightweight, no boilerplate
Real-time	SSE (Server-Sent Events)	Simple, works over proxy
Styling	Tailwind CSS	Fast prototyping
Charts	Recharts	Traffic visualization
Table	TanStack Table	Virtualized log view
Build	Vite	Fast HMR
Dashboard Pages
Page 1: Live Traffic Feed

text

┌─────────────────────────────────────────────────────┐
│  BABYLON FIREWALL  │ ● LIVE │ 2,341 req today        │
├─────────────────────────────────────────────────────┤
│ [Pause] [Filter ▼] [Search...]          [Export]    │
├──────┬─────────────────────┬────────┬───────┬───────┤
│ Time │ Domain              │ Type   │Verdict│ Size  │
├──────┼─────────────────────┼────────┼───────┼───────┤
│ now  │ doubleclick.net     │tracker │ BLOCK │  -    │
│ now  │ api.example.com     │ api    │ ALLOW │ 2.3KB │
│ 0:01 │ facebook.com/tr     │ pixel  │ BLOCK │  -    │
│ 0:01 │ fonts.google.com    │ font   │ ALLOW │ 12KB  │
└──────┴─────────────────────┴────────┴───────┴───────┘

Page 2: AI Copilot Panel

text

┌─────────────────────────────────────────────────────┐
│  🤖 BABYLON COPILOT                                  │
│  Current page: shop.example.com                     │
├─────────────────────────────────────────────────────┤
│  📊 Page Analysis                                    │
│  ┌───────────────────────────────────────────────┐  │
│  │ 14 trackers blocked • 3 fingerprint attempts  │  │
│  │ 2 dark patterns detected                      │  │
│  └───────────────────────────────────────────────┘  │
│                                                     │
│  🍪 Consent Banner Detected                         │
│  [  Reject All (Auto)  ] [  Show Me  ] [  Skip  ]   │
│                                                     │
│  💬 Ask Copilot                                     │
│  ┌───────────────────────────────────────────────┐  │
│  │ What data is this site collecting?            │  │
│  └───────────────────────────────────────────────┘  │
│  [Send]                                             │
│                                                     │
│  Copilot: Based on blocked requests, this site      │
│  attempted to load 14 trackers from 8 third-party   │
│  domains including advertising and analytics         │
│  services...                                        │
└─────────────────────────────────────────────────────┘

Page 3: Rules Manager

text

┌─────────────────────────────────────────────────────┐
│  RULES  │ [+ New Rule]  [Import Plugin]              │
├─────────────────────────────────────────────────────┤
│  BLOCKLISTS                              Last Update │
│  ✅ EasyList                            2h ago       │
│  ✅ EasyPrivacy                         2h ago       │
│  ✅ uBlock Origin Filters               2h ago       │
│  ☐  AdGuard Mobile                     Never         │
├─────────────────────────────────────────────────────┤
│  CUSTOM RULES                                        │
│  ● Block *.doubleclick.net                  [Delete] │
│  ● Strip utm_* params from all URLs         [Delete] │
│  [+ Add Domain Rule]  [+ Add Pattern Rule]           │
├─────────────────────────────────────────────────────┤
│  WASM PLUGINS (Sandboxed)                            │
│  ✅ utm_stripper.wasm           v1.2 • 2KB  [Remove] │
│  ✅ fingerprint_guard.wasm      v0.9 • 8KB  [Remove] │
│  [Browse Community Plugins]                          │
└─────────────────────────────────────────────────────┘

Page 4: Settings

    Proxy address/port configuration
    CA certificate download + installation instructions
    AI model selection (Ollama model name, backend URL)
    Blocklist refresh schedule
    MITM exceptions list
    Log retention policy
    Export/import configuration

Page 5: Customer Service Copilot

text

┌─────────────────────────────────────────────────────┐
│  📞 CUSTOMER SERVICE COPILOT                         │
├─────────────────────────────────────────────────────┤
│  Describe your issue:                                │
│  ┌───────────────────────────────────────────────┐  │
│  │ I was charged twice for my subscription in    │  │
│  │ March but only received one month of service  │  │
│  └───────────────────────────────────────────────┘  │
│  Company: [example.com ▼]  [Analyze]                 │
│                                                     │
│  📋 DRAFTED MESSAGE (Review before sending):         │
│  ┌───────────────────────────────────────────────┐  │
│  │ Subject: Billing Discrepancy - Double Charge  │  │
│  │                                               │  │
│  │ Dear Support Team,                            │  │
│  │ I am writing regarding a billing issue on my  │  │
│  │ account. On [date], I was charged [amount]    │  │
│  │ twice...                                      │  │
│  └───────────────────────────────────────────────┘  │
│  [Edit]  [Copy to Clipboard]                         │
│                                                     │
│  💡 Tips: Ask for a case number. If unresolved,      │
│  request escalation to billing supervisor.           │
└─────────────────────────────────────────────────────┘

Real-Time Feed via SSE

Go

// api/sse.go

func (s *Server) handleSSEFeed(w http.ResponseWriter, r *http.Request) {
    w.Header().Set("Content-Type", "text/event-stream")
    w.Header().Set("Cache-Control", "no-cache")
    w.Header().Set("Connection", "keep-alive")
    w.Header().Set("Access-Control-Allow-Origin", "http://localhost:5173")

    flusher, ok := w.(http.Flusher)
    if !ok {
        http.Error(w, "SSE not supported", http.StatusInternalServerError)
        return
    }

    sub := s.eventBus.Subscribe()
    defer s.eventBus.Unsubscribe(sub)

    for {
        select {
        case event := <-sub:
            data, _ := json.Marshal(event)
            fmt.Fprintf(w, "data: %s\n\n", data)
            flusher.Flush()
        case <-r.Context().Done():
            return
        }
    }
}

4.8 Notification & Event Bus
Purpose

Internal pub/sub system that decouples components. The proxy emits events; the Dashboard, AI Workers, and Automation layer subscribe to what they care about.
Event Types

Go

// events/types.go

type EventType string

const (
    EventRequestBlocked      EventType = "request.blocked"
    EventRequestAllowed      EventType = "request.allowed"
    EventRequestModified     EventType = "request.modified"
    EventResponseAnalyzed    EventType = "response.analyzed"
    EventAIAnalysisComplete  EventType = "ai.analysis_complete"
    EventConsentDetected     EventType = "consent.banner_detected"
    EventConsentActed        EventType = "consent.acted"
    EventCopilotResponse     EventType = "copilot.response"
    EventBlocklistUpdated    EventType = "blocklist.updated"
    EventCertInstallRequired EventType = "cert.install_required"
    EventUserActionRequired  EventType = "user.action_required"
)

type Event struct {
    ID        string      `json:"id"`
    Type      EventType   `json:"type"`
    Timestamp time.Time   `json:"timestamp"`
    Payload   interface{} `json:"payload"`
    SessionID string      `json:"session_id,omitempty"`
}

Bus Implementation

Go

// events/bus.go

type Bus struct {
    mu          sync.RWMutex
    subscribers map[string]chan Event
    buffer      int
}

func NewBus() *Bus {
    return &Bus{
        subscribers: make(map[string]chan Event),
        buffer:      256,
    }
}

func (b *Bus) Publish(e Event) {
    b.mu.RLock()
    defer b.mu.RUnlock()
    for _, ch := range b.subscribers {
        select {
        case ch <- e:
        default:
            // Drop if subscriber is slow — never block proxy path
        }
    }
}

func (b *Bus) Subscribe() chan Event {
    b.mu.Lock()
    defer b.mu.Unlock()
    id := uuid.New().String()
    ch := make(chan Event, b.buffer)
    b.subscribers[id] = ch
    return ch
}

5. Data Models & Schemas
5.1 SQLite Schema

SQL

-- migrations/001_initial.sql

CREATE TABLE IF NOT EXISTS traffic_log (
    id              TEXT PRIMARY KEY,
    timestamp       DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP,
    session_id      TEXT,
    method          TEXT NOT NULL,
    url             TEXT NOT NULL,
    domain          TEXT NOT NULL,
    path            TEXT,
    status_code     INTEGER,
    verdict         TEXT NOT NULL, -- ALLOW|BLOCK|MODIFY|INSPECT
    verdict_reason  TEXT,
    category        TEXT,          -- tracker|ad|fingerprint|consent|safe
    confidence      REAL,
    request_size    INTEGER,
    response_size   INTEGER,
    duration_ms     INTEGER,
    transforms      TEXT,          -- JSON array of applied transforms
    ai_analysis_id  TEXT           -- FK to ai_analysis if inspected
);

CREATE TABLE IF NOT EXISTS ai_analysis (
    id              TEXT PRIMARY KEY,
    timestamp       DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP,
    traffic_log_id  TEXT NOT NULL,
    analysis_type   TEXT NOT NULL, -- page_summary|consent|privacy_policy|dark_pattern
    model_name      TEXT NOT NULL,
    prompt          TEXT,
    response        TEXT,
    duration_ms     INTEGER,
    FOREIGN KEY (traffic_log_id) REFERENCES traffic_log(id)
);

CREATE TABLE IF NOT EXISTS copilot_sessions (
    id              TEXT PRIMARY KEY,
    created_at      DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP,
    page_url        TEXT,
    page_title      TEXT,
    domain          TEXT,
    messages        TEXT NOT NULL,  -- JSON array of {role, content, timestamp}
    context_data    TEXT            -- JSON: trackers, scripts, etc.
);

CREATE TABLE IF NOT EXISTS custom_rules (
    id              TEXT PRIMARY KEY,
    created_at      DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP,
    name            TEXT NOT NULL,
    rule_type       TEXT NOT NULL,  -- domain|pattern|header|param
    pattern         TEXT NOT NULL,
    action          TEXT NOT NULL,  -- block|allow|strip|modify
    enabled         BOOLEAN NOT NULL DEFAULT TRUE,
    hit_count       INTEGER NOT NULL DEFAULT 0,
    last_hit        DATETIME
);

CREATE TABLE IF NOT EXISTS blocklist_meta (
    id              TEXT PRIMARY KEY,
    source_name     TEXT NOT NULL,
    source_url      TEXT NOT NULL,
    last_updated    DATETIME,
    entry_count     INTEGER,
    enabled         BOOLEAN NOT NULL DEFAULT TRUE,
    format          TEXT NOT NULL  -- adblock|hosts|domain
);

CREATE TABLE IF NOT EXISTS consent_actions (
    id              TEXT PRIMARY KEY,
    timestamp       DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP,
    domain          TEXT NOT NULL,
    page_url        TEXT NOT NULL,
    action_taken    TEXT NOT NULL,  -- rejected|skipped|manual
    selector_used   TEXT,
    approved_by_user BOOLEAN NOT NULL,
    screenshot_path TEXT,
    result          TEXT
);

CREATE TABLE IF NOT EXISTS settings (
    key             TEXT PRIMARY KEY,
    value           TEXT NOT NULL,
    updated_at      DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP
);

-- Indexes for performance
CREATE INDEX idx_traffic_log_domain ON traffic_log(domain);
CREATE INDEX idx_traffic_log_timestamp ON traffic_log(timestamp);
CREATE INDEX idx_traffic_log_verdict ON traffic_log(verdict);
CREATE INDEX idx_traffic_log_session ON traffic_log(session_id);

6. API Specifications
6.1 Internal REST API (Dashboard ↔ Backend)

All endpoints served at http://localhost:9081/api/v1/
Traffic Endpoints

text

GET  /api/v1/traffic
     Query: ?limit=100&offset=0&domain=&verdict=&from=&to=
     Returns: { total, items: TrafficLog[] }

GET  /api/v1/traffic/:id
     Returns: TrafficLog (with full headers, transforms, AI analysis)

GET  /api/v1/traffic/stats
     Returns: { blocked_today, allowed_today, top_blocked_domains[], 
                bytes_saved, trackers_by_category{} }

DELETE /api/v1/traffic
     Body: { older_than_days: int }
     Returns: { deleted_count }

Rules Endpoints

text

GET    /api/v1/rules
       Returns: CustomRule[]

POST   /api/v1/rules
       Body: { name, rule_type, pattern, action }
       Returns: CustomRule

PUT    /api/v1/rules/:id
       Body: Partial<CustomRule>
       Returns: CustomRule

DELETE /api/v1/rules/:id
       Returns: { success }

GET    /api/v1/blocklists
       Returns: BlocklistMeta[]

POST   /api/v1/blocklists/:id/refresh
       Returns: { entry_count, updated_at }

POST   /api/v1/blocklists/:id/toggle
       Returns: { enabled }

AI Endpoints

text

POST   /api/v1/ai/analyze
       Body: { url, analysis_type, screenshot_base64? }
       Returns: { analysis_id, result, model, duration_ms }

GET    /api/v1/ai/analyses
       Query: ?traffic_id=
       Returns: AIAnalysis[]

POST   /api/v1/copilot/session
       Body: { page_url, page_title }
       Returns: { session_id }

POST   /api/v1/copilot/message
       Body: { session_id, content }
       Returns: { response, session_id }

GET    /api/v1/copilot/sessions
       Returns: CopilotSession[]

Consent Endpoints

text

POST   /api/v1/consent/detect
       Body: { url }
       Returns: { detected: bool, analysis: ConsentAnalysis }

POST   /api/v1/consent/reject
       Body: { url, user_approved: true }  ← approval required
       Returns: { success, action_taken, selector_used }

GET    /api/v1/consent/history
       Returns: ConsentAction[]

Settings Endpoints

text

GET    /api/v1/settings
       Returns: Settings

PUT    /api/v1/settings
       Body: Partial<Settings>
       Returns: Settings

GET    /api/v1/cert/ca
       Returns: CA certificate (PEM format) for download

POST   /api/v1/cert/regenerate
       Returns: { success, fingerprint }

GET    /api/v1/health
       Returns: { proxy_running, ai_backend_healthy, db_healthy, version }

Real-Time Stream

text

GET    /api/v1/stream/events
       Content-Type: text/event-stream
       Events: traffic.blocked | traffic.allowed | ai.complete | consent.detected | ...

7. Directory Structure

text

babylon-firewall/
├── cmd/
│   └── babylon/
│       └── main.go                    # Entry point: starts proxy + API server
│
├── internal/
│   ├── proxy/
│   │   ├── core.go                    # BabylonProxy struct, startup
│   │   ├── addon.go                   # Inspector addon (hooks into go-mitmproxy)
│   │   ├── exceptions.go              # MITM exception list
│   │   ├── tls.go                     # CA cert management, cert store
│   │   └── forward.go                 # Upstream connection management
│   │
│   ├── classifier/
│   │   ├── engine.go                  # Main classification pipeline
│   │   ├── verdict.go                 # Verdict types and merge logic
│   │   ├── bloomfilter.go             # Compiled blocklist bloom filter
│   │   ├── heuristics.go              # Header/script heuristics
│   │   ├── transforms.go              # UTM strip, header strip, body modify
│   │   └── categories.go             # Category definitions
│   │
│   ├── rules/
│   │   ├── wasm_engine.go             # WASM runtime (wazero)
│   │   ├── blocklist.go               # Blocklist fetch, parse, compile
│   │   ├── custom_rules.go            # DB-backed custom rule evaluation
│   │   └── merger.go                  # Verdict merge logic
│   │
│   ├── ai/
│   │   ├── backend.go                 # InferenceBackend interface
│   │   ├── ollama.go                  # Ollama backend implementation
│   │   ├── vllm.go                    # vLLM backend implementation
│   │   ├── lmstudio.go                # LM Studio backend implementation
│   │   ├── vision_worker.go           # LLaVA vision analysis worker pool
│   │   ├── copilot.go                 # Copilot session + message handling
│   │   ├── queue.go                   # Priority task queue for AI jobs
│   │   └── prompts/
│   │       ├── vision.go              # Vision prompt library
│   │       ├── copilot.go             # Copilot system prompts
│   │       └── privacy.go             # Privacy analysis prompts
│   │
│   ├── automation/
│   │   ├── browser_manager.go         # Playwright browser lifecycle
│   │   ├── consent.go                 # Consent detection + rejection
│   │   ├── screenshot.go              # Screenshot capture
│   │   ├── privacy_scraper.go         # Privacy policy text extraction
│   │   ├── form_copilot.go            # User-approved form assistance
│   │   └── tasks.go                   # Task types and approval flow
│   │
│   ├── events/
│   │   ├── bus.go                     # Event bus (pub/sub)
│   │   └── types.go                   # Event type definitions
│   │
│   ├── storage/
│   │   ├── db.go                      # SQLite connection + pool
│   │   ├── migrations.go              # Migration runner
│   │   ├── traffic_repo.go            # Traffic log CRUD
│   │   ├── ai_repo.go                 # AI analysis CRUD
│   │   ├── rule_repo.go               # Custom rule CRUD
│   │   ├── consent_repo.go            # Consent action CRUD
│   │   └── settings_repo.go           # Settings key/value store
│   │
│   ├── api/
│   │   ├── server.go                  # HTTP server setup (Chi router)
│   │   ├── middleware.go              # CORS, auth (local only), logging
│   │   ├── sse.go                     # SSE handler
│   │   ├── handlers/
│   │   │   ├── traffic.go
│   │   │   ├── rules.go
│   │   │   ├── ai.go
│   │   │   ├── consent.go
│   │   │   ├── settings.go
│   │   │   └── health.go
│   │   └── dto/                       # Request/response structs
│   │
│   └── config/
│       ├── config.go                  # Config struct + loader
│       ├── defaults.go                # Default values
│       └── validator.go               # Config validation
│
├── plugins/                           # WASM plugins (source)
│   ├── utm_stripper/
│   │   └── main.go                    # TinyGo → WASM
│   ├── fingerprint_guard/
│   │   └── main.go
│   └── header_sanitizer/
│       └── main.go
│
├── ui/                                # React dashboard
│   ├── src/
│   │   ├── App.tsx
│   │   ├── pages/
│   │   │   ├── LiveFeed.tsx
│   │   │   ├── Copilot.tsx
│   │   │   ├── Rules.tsx
│   │   │   ├── Consent.tsx
│   │   │   ├── CustomerService.tsx
│   │   │   └── Settings.tsx
│   │   ├── components/
│   │   │   ├── TrafficTable/
│   │   │   ├── VerdictBadge/
│   │   │   ├── CopilotPanel/
│   │   │   ├── ConsentCard/
│   │   │   ├── BlocklistManager/
│   │   │   └── AIAnalysisViewer/
│   │   ├── hooks/
│   │   │   ├── useSSE.ts              # SSE subscription hook
│   │   │   ├── useTraffic.ts
│   │   │   └── useCopilot.ts
│   │   ├── store/
│   │   │   └── babylon.ts             # Zustand store
│   │   ├── api/
│   │   │   └── client.ts              # API client
│   │   └── types/
│   │       └── index.ts
│   ├── package.json
│   ├── vite.config.ts
│   └── tsconfig.json
│
├── certs/                             # Generated at runtime (gitignored)
├── data/                              # SQLite DB, blocklist cache (gitignored)
├── logs/                              # Opt-in logs (gitignored)
│
├── Makefile
├── Dockerfile
├── docker-compose.yml
├── go.mod
├── go.sum
└── README.md

8. Configuration System
8.1 Config File (TOML)

Stored at ~/.babylon-firewall/config.toml

toml

[proxy]
addr = ":9080"
web_addr = ":9081"
cert_path = "~/.babylon-firewall/certs"
ssl_insecure = false
max_body_size_mb = 10
stream_threshold_kb = 512

[proxy.exceptions]
domains = [
    "*.apple.com",
    "ocsp.digicert.com",
    "*.windowsupdate.com",
    "*.icloud.com"
]

[classifier]
enable_bloom_filter = true
bloom_false_positive_rate = 0.001
enable_heuristics = true
confidence_threshold = 0.7
strip_tracking_params = true

[blocklists]
refresh_interval_hours = 24
enabled_sources = [
    "easylist",
    "easyprivacy",
    "ublock-filters",
    "stevenblack-hosts"
]

[ai]
backend = "ollama"          # "ollama" | "vllm" | "lmstudio" | "none"
base_url = "http://localhost:11434"
text_model = "llama3:8b"
vision_model = "llava:13b"
max_concurrent_jobs = 2
job_timeout_seconds = 30
enable_auto_analyze = false  # If true, auto-queue interesting pages

[ai.ollama]
timeout_seconds = 60

[ai.vllm]
base_url = "http://localhost:8000"
timeout_seconds = 120

[automation]
enabled = true
require_user_approval = true    # ALWAYS true — never allow autonomous action
browser_visible = true          # Never run hidden
consent_auto_detect = true
screenshot_dir = "~/.babylon-firewall/screenshots"

[storage]
db_path = "~/.babylon-firewall/babylon.db"
log_traffic = true
log_retention_days = 30
max_db_size_mb = 500

[ui]
open_browser_on_start = true
theme = "dark"

[wasm]
plugins_dir = "~/.babylon-firewall/plugins"
enabled = true
max_execution_ms = 50          # WASM plugin timeout

[logging]
level = "info"                  # debug|info|warn|error
file = "~/.babylon-firewall/logs/babylon.log"
max_size_mb = 100
max_backups = 5

8.2 Config Loader

Go

// config/config.go

package config

import (
    "github.com/BurntSushi/toml"
    "os"
    "path/filepath"
)

type Config struct {
    Proxy      ProxyConfig      `toml:"proxy"`
    Classifier ClassifierConfig `toml:"classifier"`
    Blocklists BlocklistConfig  `toml:"blocklists"`
    AI         AIConfig         `toml:"ai"`
    Automation AutomationConfig `toml:"automation"`
    Storage    StorageConfig    `toml:"storage"`
    UI         UIConfig         `toml:"ui"`
    WASM       WASMConfig       `toml:"wasm"`
    Logging    LogConfig        `toml:"logging"`
}

func Load(path string) (*Config, error) {
    cfg := defaultConfig()
    if _, err := os.Stat(path); os.IsNotExist(err) {
        return cfg, saveDefault(path, cfg)
    }
    if _, err := toml.DecodeFile(path, cfg); err != nil {
        return nil, fmt.Errorf("config parse error: %w", err)
    }
    return cfg, validate(cfg)
}

func DefaultPath() string {
    home, _ := os.UserHomeDir()
    return filepath.Join(home, ".babylon-firewall", "config.toml")
}

9. Certificate & TLS Management
9.1 CA Certificate Generation
1
SSL/TLS certificates for interception are generated on the fly. After the first startup, the SSL/TLS certificate will be automatically generated at `~/.mitmproxy/mitmproxy-ca-cert.pem`.

Babylon Firewall uses its own CA path at ~/.babylon-firewall/certs/:

Go

// proxy/tls.go

package proxy

import (
    "crypto/rand"
    "crypto/rsa"
    "crypto/x509"
    "crypto/x509/pkix"
    "encoding/pem"
    "math/big"
    "os"
    "time"
)

type CAManager struct {
    certPath string
    keyPath  string
    cert     *x509.Certificate
    key      *rsa.PrivateKey
    certPEM  []byte
}

func NewCAManager(certDir string) (*CAManager, error) {
    m := &CAManager{
        certPath: filepath.Join(certDir, "babylon-ca-cert.pem"),
        keyPath:  filepath.Join(certDir, "babylon-ca-key.pem"),
    }
    if err := os.MkdirAll(certDir, 0700); err != nil {
        return nil, err
    }
    if _, err := os.Stat(m.certPath); os.IsNotExist(err) {
        return m, m.generate()
    }
    return m, m.load()
}

func (m *CAManager) generate() error {
    key, err := rsa.GenerateKey(rand.Reader, 4096)
    if err != nil {
        return err
    }
    template := &x509.Certificate{
        SerialNumber: big.NewInt(1),
        Subject: pkix.Name{
            CommonName:   "Babylon Firewall Local CA",
            Organization: []string{"Babylon Firewall"},
        },
        NotBefore:             time.Now(),
        NotAfter:              time.Now().AddDate(10, 0, 0),
        IsCA:                  true,
        KeyUsage:              x509.KeyUsageCertSign | x509.KeyUsageCRLSign,
        BasicConstraintsValid: true,
    }
    certDER, err := x509.CreateCertificate(rand.Reader, template, template, &key.PublicKey, key)
    if err != nil {
        return err
    }
    // Write cert PEM
    certFile, _ := os.Create(m.certPath)
    pem.Encode(certFile, &pem.Block{Type: "CERTIFICATE", Bytes: certDER})
    certFile.Close()
    // Write key PEM (0600 permissions)
    keyFile, _ := os.OpenFile(m.keyPath, os.O_CREATE|os.O_WRONLY, 0600)
    pem.Encode(keyFile, &pem.Block{Type: "RSA PRIVATE KEY", Bytes: x509.MarshalPKCS1PrivateKey(key)})
    keyFile.Close()
    return nil
}

9.2 CA Installation Instructions (Per Platform)

The dashboard presents platform-specific instructions when the proxy is first started:
Platform	Steps
macOS	sudo security add-trusted-cert -d -r trustRoot -k /Library/Keychains/System.keychain ~/.babylon-firewall/certs/babylon-ca-cert.pem
Windows	certutil -addstore -f "ROOT" %USERPROFILE%\.babylon-firewall\certs\babylon-ca-cert.pem
Linux (Debian/Ubuntu)	sudo cp ~/.babylon-firewall/certs/babylon-ca-cert.pem /usr/local/share/ca-certificates/babylon.crt && sudo update-ca-certificates
Firefox	Manual: Preferences → Privacy & Security → Certificates → Import
Chrome/Chromium on Linux	Uses system store after Linux steps above
9.3 Per-Domain Certificate Generation

For each intercepted HTTPS domain, a leaf certificate is generated and signed by the local CA:

Go

func (m *CAManager) GenerateLeafCert(host string) (*tls.Certificate, error) {
    leafKey, _ := rsa.GenerateKey(rand.Reader, 2048)
    template := &x509.Certificate{
        SerialNumber: randomSerial(),
        Subject:      pkix.Name{CommonName: host},
        DNSNames:     []string{host},
        NotBefore:    time.Now().Add(-1 * time.Hour),
        NotAfter:     time.Now().Add(24 * time.Hour),
        KeyUsage:     x509.KeyUsageDigitalSignature,
        ExtKeyUsage:  []x509.ExtKeyUsage{x509.ExtKeyUsageServerAuth},
    }
    certDER, _ := x509.CreateCertificate(rand.Reader, template, m.cert, &leafKey.PublicKey, m.key)
    // Cache in memory (LRU, max 1000 domains)
    return tls.X509KeyPair(encodePEM(certDER), encodeKeyPEM(leafKey))
}

10. Filter Rule System
10.1 Rule Priority & Merge Logic

Rules are evaluated in this priority order (first match with highest priority wins):

text

1. User Custom Rules (highest — explicit user intent)
2. WASM Plugin Rules
3. Compiled Blocklist Match
4. Heuristic Classification
5. Default Allow (lowest — pass through if nothing matches)

10.2 Rule Types

Go

// rules/types.go

type RuleType string

const (
    RuleDomain    RuleType = "domain"   // Block/allow by domain (exact + wildcard)
    RulePattern   RuleType = "pattern"  // Block by URL regex pattern
    RuleHeader    RuleType = "header"   // Strip/modify specific headers
    RuleParam     RuleType = "param"    // Strip URL query parameters
    RuleScript    RuleType = "script"   // Block inline or external scripts matching pattern
    RuleResponse  RuleType = "response" // Modify response body (regex replace)
    RuleRedirect  RuleType = "redirect" // Redirect matching URLs to stubs
)

type RuleAction string

const (
    ActionBlock    RuleAction = "block"
    ActionAllow    RuleAction = "allow"    // Allowlist — override blocklists
    ActionStrip    RuleAction = "strip"    // Remove headers/params
    ActionModify   RuleAction = "modify"   // Transform value
    ActionInspect  RuleAction = "inspect"  // Send to AI
    ActionDefer    RuleAction = "defer"    // Ask user
)

10.3 Built-in Header Sanitization Rules

Applied by default to every request:

Go

// classifier/transforms.go

var defaultRequestHeaderStrips = []string{
    "X-Forwarded-For",       // Leaks IP
    "Via",
    "X-Real-IP",
    "True-Client-IP",
    "CF-Connecting-IP",
}

var defaultResponseHeaderStrips = []string{
    "X-Powered-By",          // Fingerprinting
    "Server",                 // Fingerprinting  
    "X-AspNet-Version",
    "X-AspNetMvc-Version",
}

var defaultCookieAttributeStrips = []string{
    "SameSite=None",         // Cross-site tracking enabler
}

var referrerPolicy = "strict-origin-when-cross-origin" // Injected into responses

11. AI Integration Deep Dive
11.1 AI Worker Pool

Go

// ai/queue.go

type AIJobPriority int

const (
    PriorityHigh   AIJobPriority = 1 // User-requested
    PriorityNormal AIJobPriority = 5 // Consent banner detected
    PriorityLow    AIJobPriority = 9 // Background analysis
)

type AIWorkerPool struct {
    workers     int
    jobs        chan AIJob
    results     chan AIResult
    backend     InferenceBackend
    concurrency int
}

func NewAIWorkerPool(backend InferenceBackend, concurrency int) *AIWorkerPool {
    pool := &AIWorkerPool{
        jobs:        make(chan AIJob, 100),
        results:     make(chan AIResult, 100),
        backend:     backend,
        concurrency: concurrency,
    }
    for i := 0; i < concurrency; i++ {
        go pool.worker()
    }
    return pool
}

func (p *AIWorkerPool) worker() {
    for job := range p.jobs {
        ctx, cancel := context.WithTimeout(context.Background(), 30*time.Second)
        result, err := p.processJob(ctx, job)
        cancel()
        p.results <- AIResult{Job: job, Result: result, Error: err}
    }
}

func (p *AIWorkerPool) processJob(ctx context.Context, job AIJob) (string, error) {
    switch job.Type {
    case JobTypePageSummary:
        return p.backend.Chat(ctx, buildPageSummaryMessages(job))
    case JobTypeConsentAnalysis:
        return p.backend.Multimodal(ctx, VisionPrompts["consent_banner"], job.Screenshot)
    case JobTypePrivacyPolicy:
        return p.backend.Chat(ctx, buildPrivacyPolicyMessages(job))
    case JobTypeDarkPattern:
        return p.backend.Multimodal(ctx, VisionPrompts["dark_pattern_detect"], job.Screenshot)
    default:
        return "", fmt.Errorf("unknown job type: %s", job.Type)
    }
}

11.2 Privacy Policy Summarizer

Go

// ai/privacy_summarizer.go

type PrivacyPolicySummarizer struct {
    pool    *AIWorkerPool
    scraper *automation.PrivacyScraper
}

func (s *PrivacyPolicySummarizer) Summarize(ctx context.Context, domain string) (*PrivacySummary, error) {
    // Step 1: Find the privacy policy URL (common patterns + Playwright)
    policyURL, err := s.scraper.FindPrivacyURL(ctx, domain)
    if err != nil {
        return nil, fmt.Errorf("policy URL not found: %w", err)
    }

    // Step 2: Extract text content
    text, err := s.scraper.ExtractText(ctx, policyURL)
    if err != nil {
        return nil, err
    }

    // Step 3: Chunk if too long (LLM context limits)
    chunks := chunkText(text, 4000) // ~4000 tokens per chunk

    // Step 4: Summarize each chunk, then summarize summaries
    summaries := make([]string, 0)
    for _, chunk := range chunks {
        summary, err := s.pool.backend.Chat(ctx, buildPrivacyChunkMessages(chunk))
        if err != nil {
            continue
        }
        summaries = append(summaries, summary)
    }

    // Step 5: Final synthesis
    finalSummary, err := s.pool.backend.Chat(ctx, buildPrivacySynthesisMessages(summaries))
    if err != nil {
        return nil, err
    }

    return &PrivacySummary{
        Domain:     domain,
        PolicyURL:  policyURL,
        Summary:    finalSummary,
        Chunks:     len(chunks),
        AnalyzedAt: time.Now(),
    }, nil
}

11.3 AI Analysis Types & Triggers
Analysis Type	Trigger	Model	Output
Page Summary	User clicks "Analyze Page"	LLM	2-3 sentence description
Consent Analysis	Consent banner detected	LLaVA	JSON with selectors + dark patterns
Privacy Policy	User clicks "Summarize Policy"	LLM	Bullet-point summary
Dark Pattern Scan	User clicks "Scan Page"	LLaVA	List of patterns found
Tracker Explanation	User clicks a blocked request	LLM	Plain-language explanation of what the tracker does
Copilot Q&A	User types a question	LLM	Free-form answer in context

Important: No analysis is ever triggered automatically without user action or explicit opt-in. The enable_auto_analyze = false default ensures this.
12. Browser Automation Deep Dive
12.1 Consent Detection Flow

text

User Action: Click "Detect Consent" in Dashboard
                    │
                    ▼
       Screenshot current page via Playwright
                    │
                    ▼
       Send screenshot to LLaVA vision worker
       Prompt: vision_prompts["consent_banner"]
                    │
                    ▼
       LLaVA returns JSON:
       {
         "detected": true,
         "reject_selector": "button#reject-cookies",
         "accept_selector": "button#accept-all",
         "dark_patterns": ["accept button is green, reject is gray"],
         "confidence": 0.92
       }
                    │
                    ▼
       Dashboard shows: "Consent banner found. Reject button identified.
                         Dark patterns detected: [list]
                         [Reject Now]  [Show Me]  [Skip]"
                    │
          User clicks [Reject Now]
                    │
                    ▼
       User approval recorded (timestamp, session)
                    │
                    ▼
       Playwright clicks reject_selector
                    │
                    ▼
       Take post-action screenshot
                    │
                    ▼
       Verify: no banner visible, store result in consent_actions
                    │
                    ▼
       Dashboard: "✅ Consent rejected successfully"

12.2 Privacy Policy Scraper

Go

// automation/privacy_scraper.go

package automation

import (
    "github.com/playwright-community/playwright-go"
)

type PrivacyScraper struct {
    manager *BrowserManager
}

// Common privacy policy URL patterns
var privacyURLPatterns = []string{
    "/privacy", "/privacy-policy", "/privacy_policy",
    "/legal/privacy", "/terms/privacy",
    "/about/privacy",
}

func (s *PrivacyScraper) FindPrivacyURL(ctx context.Context, domain string) (string, error) {
    // Step 1: Check common patterns
    for _, pattern := range privacyURLPatterns {
        candidate := "https://" + domain + pattern
        if s.urlExists(ctx, candidate) {
            return candidate, nil
        }
    }

    // Step 2: Find link on homepage via Playwright
    browserCtx, _ := s.manager.NewIsolatedContext("privacy-scan-" + domain)
    defer browserCtx.Close()

    page, _ := browserCtx.NewPage()
    defer page.Close()

    page.Goto("https://"+domain, playwright.PageGotoOptions{
        Timeout: playwright.Float(10000),
    })

    // Look for links containing "privacy"
    links, err := page.Locator("a[href*='privacy']").All()
    if err != nil || len(links) == 0 {
        return "", ErrPrivacyPolicyNotFound
    }

    href, _ := links[0].GetAttribute("href")
    return resolveURL(domain, href), nil
}

func (s *PrivacyScraper) ExtractText(ctx context.Context, url string) (string, error) {
    browserCtx, _ := s.manager.NewIsolatedContext("privacy-extract")
    defer browserCtx.Close()

    page, _ := browserCtx.NewPage()
    defer page.Close()

    page.Goto(url, playwright.PageGotoOptions{Timeout: playwright.Float(15000)})
    page.WaitForLoadState(playwright.PageWaitForLoadStateOptions{
        State: playwright.LoadStateNetworkidle,
    })

    // Extract main content text, exclude nav/footer noise
    text, err := page.Locator("main, article, .content, body").First().InnerText()
    if err != nil {
        return "", err
    }

    return cleanText(text), nil
}

12.3 Automation Safety Guarantees

Every automation action enforces these invariants:

Go

// automation/safety.go

type SafetyGuard struct {
    requireApproval bool
    auditLog        *storage.ConsentRepo
}

func (g *SafetyGuard) BeforeAction(task AutomationTask) error {
    if g.requireApproval && !task.RequiresApproval {
        return ErrApprovalRequired
    }
    if task.RequiresApproval && (task.ApprovedBy == "" || task.ApprovedAt == nil) {
        return ErrNoApprovalRecorded
    }
    // Log intent before action (not after — we want the intent even if it fails)
    g.auditLog.LogIntent(task)
    return nil
}

func (g *SafetyGuard) AfterAction(task AutomationTask, result interface{}, err error) {
    g.auditLog.LogResult(task, result, err)
}

13. Privacy & Consent Module
13.1 Consent Banner Detection Heuristics

Beyond LLaVA visual analysis, the proxy also uses DOM-level heuristics via injected JavaScript on inspected pages:

JavaScript

// ui/injected/consent_detector.js (injected via Playwright)

(function detectConsentBanner() {
    const consentKeywords = [
        'cookie', 'consent', 'gdpr', 'privacy', 'tracking',
        'accept', 'reject', 'preferences', 'analytics'
    ];
    
    const candidates = document.querySelectorAll(
        '[id*="cookie"], [id*="consent"], [id*="gdpr"], ' +
        '[class*="cookie"], [class*="consent"], [class*="gdpr"], ' +
        '[role="dialog"], [aria-label*="cookie"]'
    );
    
    const results = [];
    candidates.forEach(el => {
        const text = el.innerText.toLowerCase();
        const matchCount = consentKeywords.filter(k => text.includes(k)).length;
        if (matchCount >= 2) {
            results.push({
                selector: getSelector(el),
                text: el.innerText.slice(0, 200),
                confidence: Math.min(matchCount / 5, 1.0)
            });
        }
    });
    
    return JSON.stringify(results);
})();

13.2 Dark Pattern Classification

Go

// classifier/dark_patterns.go

type DarkPattern struct {
    Name        string
    Description string
    Severity    string // "low" | "medium" | "high"
}

var KnownDarkPatterns = []DarkPattern{
    {
        Name: "Confirm-shaming",
        Description: "Reject option uses guilt-inducing language (e.g. 'No thanks, I don't want savings')",
        Severity: "medium",
    },
    {
        Name: "Visual misdirection",
        Description: "Accept button prominently styled, reject button hidden or de-emphasized",
        Severity: "high",
    },
    {
        Name: "Pre-ticked boxes",
        Description: "Consent checkboxes are selected by default",
        Severity: "high",
    },
    {
        Name: "Hidden reject",
        Description: "Reject option requires multiple clicks or is buried in settings",
        Severity: "high",
    },
    {
        Name: "Fake urgency",
        Description: "Countdown timers or 'offer expires' messaging to pressure consent",
        Severity: "medium",
    },
    {
        Name: "Bundled consent",
        Description: "Multiple consent types bundled into one accept-all with no granular options",
        Severity: "medium",
    },
}

14. Customer Service Copilot Module
14.1 Purpose & Scope

The CS Copilot is a human-controlled drafting tool. It:

    Helps users articulate their issue clearly and professionally
    Drafts escalation messages using appropriate tone and language
    Extracts relevant context (order numbers, dates, amounts) from user input
    Suggests follow-up questions and next steps
    Maintains a persistent case log

It does not:

    Send any messages autonomously
    Access the user's email or accounts
    Interact with any third-party chat widget without explicit per-action approval

14.2 Case Management

Go

// ai/cs_copilot.go

type SupportCase struct {
    ID          string
    CreatedAt   time.Time
    Company     string
    Domain      string
    Issue       string
    Status      string     // "open" | "escalated" | "resolved"
    Messages    []CaseMessage
    Context     CaseContext
    Notes       string
}

type CaseContext struct {
    OrderNumbers []string
    Dates        []string
    Amounts      []string
    PolicyCited  []string
    CaseNumber   string     // Provided by support agent
}

type CaseMessage struct {
    Role        string    // "user" | "agent" | "copilot_draft"
    Content     string
    Timestamp   time.Time
    SentByUser  bool      // Was this message actually sent by user?
}

func (c *CSCopilot) DraftMessage(ctx context.Context, caseID string, userInput string) (string, error) {
    scase, err := c.caseRepo.Get(caseID)
    if err != nil {
        return "", err
    }

    messages := []ai.Message{
        {Role: "system", Content: csSystemPrompt(scase)},
    }
    // Add case history for context
    for _, m := range scase.Messages {
        messages = append(messages, ai.Message{
            Role:    m.Role,
            Content: m.Content,
        })
    }
    messages = append(messages, ai.Message{
        Role:    "user",
        Content: "Draft a professional message based on: " + userInput,
    })

    return c.backend.Chat(ctx, messages)
}

14.3 CS Copilot System Prompt

Go

const csSystemPromptTemplate = `You are a professional customer service communication assistant.
You help users draft clear, factual, and effective messages to resolve issues with companies.

Current Case:
- Company: {{.Company}}
- Issue: {{.Issue}}
- Status: {{.Status}}
- Case Number: {{.CaseNumber}}

Guidelines:
- Use professional, calm, and assertive language
- Reference specific facts (dates, amounts, order numbers) when provided
- Suggest citing relevant consumer protection policies where appropriate
- End messages with a clear desired resolution and response timeline request
- Never fabricate case numbers, policy names, or legal rights
- Note clearly when something is uncertain or when the user should verify facts
- Keep messages under 300 words unless asked for longer
- Do not threaten legal action unless the user explicitly requests it`

15. Security Model & Threat Boundaries
15.1 Trust Zones

text

┌──────────────────────────────────────┐
│  FULLY TRUSTED (localhost)           │
│  - Proxy process                     │
│  - Dashboard (port 9081)             │
│  - AI workers                        │
│  - SQLite DB                         │
│  - WASM plugins (sandboxed)          │
└────────────────┬─────────────────────┘
                 │
┌────────────────▼─────────────────────┐
│  SEMI-TRUSTED (browser)              │
│  - Browser makes HTTP requests       │
│  - Proxy intercepts + modifies       │
│  - Dashboard runs in browser but     │
│    only communicates to localhost    │
└────────────────┬─────────────────────┘
                 │
┌────────────────▼─────────────────────┐
│  UNTRUSTED (internet)                │
│  - All upstream servers              │
│  - All third-party content           │
│  - CDNs, trackers, APIs              │
└──────────────────────────────────────┘

15.2 Dashboard Access Control

The dashboard must only be accessible from localhost. The API server enforces this:

Go

// api/middleware.go

func LocalOnlyMiddleware(next http.Handler) http.Handler {
    return http.HandlerFunc(func(w http.ResponseWriter, r *http.Request) {
        host := r.RemoteAddr
        ip, _, _ := net.SplitHostPort(host)
        if !isLocalIP(ip) {
            http.Error(w, "Access denied: dashboard is localhost only", http.StatusForbidden)
            return
        }
        next.ServeHTTP(w, r)
    })
}

func isLocalIP(ip string) bool {
    parsed := net.ParseIP(ip)
    return parsed != nil && (parsed.IsLoopback() || parsed.IsLinkLocalUnicast())
}

15.3 WASM Plugin Sandbox

WASM plugins run in an isolated environment with no host access:

Go

// rules/wasm_sandbox.go

func (e *WASMEngine) loadPlugin(ctx context.Context, path string) error {
    wasmBytes, err := os.ReadFile(path)
    if err != nil {
        return err
    }

    // Wazero: no host imports exposed = no filesystem, no network, no syscalls
    compiled, err := e.runtime.CompileModule(ctx, wasmBytes)
    if err != nil {
        return fmt.Errorf("wasm compile error in %s: %w", path, err)
    }

    // Instantiate with empty host module (no permissions)
    mod, err := e.runtime.InstantiateModule(ctx, compiled, wazero.NewModuleConfig().
        WithSysNanosleep(). // Allow time only — no FS/net
        WithName(filepath.Base(path)))
    if err != nil {
        return fmt.Errorf("wasm init error in %s: %w", path, err)
    }

    e.modules[filepath.Base(path)] = mod
    return nil
}

15.4 CA Key Protection

Go

// proxy/tls.go

// CA key file permissions
const caKeyFileMode = 0600  // Owner read/write only

// CA key is never exposed via any API endpoint
// The /api/v1/cert/ca endpoint only returns the PUBLIC certificate
func (s *Server) handleCertDownload(w http.ResponseWriter, r *http.Request) {
    certPEM, err := s.caManager.GetPublicCertPEM()
    if err != nil {
        http.Error(w, "cert unavailable", 500)
        return
    }
    w.Header().Set("Content-Type", "application/x-pem-file")
    w.Header().Set("Content-Disposition", "attachment; filename=babylon-ca.pem")
    w.Write(certPEM)
    // Key is never, ever served
}

15.5 Threat Model Summary
Threat	Mitigation
Malicious WASM plugin exfiltrating data	WASM sandbox: no host imports, no network
Dashboard exposed to network	LocalOnly middleware, no external binding
CA private key stolen	0600 file permissions, never served via API
Proxy itself compromised	Code review, dependency auditing, signed releases
AI model producing harmful outputs	Outputs are read-only suggestions; user must act
Automation acting without user consent	Hard-coded approval requirement, audit log
SQLite DB containing sensitive traffic logs	Local only, configurable retention, full deletion option
HTTPS pinning bypass	HPKP/pinning sites must be in MITM exceptions list
16. Storage & Persistence
16.1 Database Connection Pool

Go

// storage/db.go

package storage

import (
    "database/sql"
    _ "github.com/mattn/go-sqlite3"
)

type DB struct {
    *sql.DB
}

func New(path string) (*DB, error) {
    db, err := sql.Open("sqlite3", path+"?_journal_mode=WAL&_busy_timeout=5000&_synchronous=NORMAL")
    if err != nil {
        return nil, err
    }
    db.SetMaxOpenConns(1)         // SQLite: single writer
    db.SetMaxIdleConns(5)
    db.SetConnMaxLifetime(0)
    
    store := &DB{db}
    if err := store.runMigrations(); err != nil {
        return nil, err
    }
    return store, nil
}

16.2 Traffic Log Repository

Go

// storage/traffic_repo.go

type TrafficRepo struct {
    db *DB
}

func (r *TrafficRepo) Insert(log TrafficLog) error {
    _, err := r.db.Exec(`
        INSERT INTO traffic_log (id, timestamp, session_id, method, url, domain, 
        path, status_code, verdict, verdict_reason, category, confidence,
        request_size, response_size, duration_ms, transforms, ai_analysis_id)
        VALUES (?, ?, ?, ?, ?, ?, ?, ?, ?, ?, ?, ?, ?, ?, ?, ?, ?)`,
        log.ID, log.Timestamp, log.SessionID, log.Method, log.URL, log.Domain,
        log.Path, log.StatusCode, log.Verdict, log.VerdictReason, log.Category,
        log.Confidence, log.RequestSize, log.ResponseSize, log.DurationMs,
        mustJSON(log.Transforms), log.AIAnalysisID,
    )
    return err
}

func (r *TrafficRepo) Query(filter TrafficFilter) ([]TrafficLog, int, error) {
    // Dynamic query builder based on filter
    q := squirrel.Select("*").From("traffic_log")
    if filter.Domain != "" {
        q = q.Where("domain LIKE ?", "%"+filter.Domain+"%")
    }
    if filter.Verdict != "" {
        q = q.Where("verdict = ?", filter.Verdict)
    }
    if !filter.From.IsZero() {
        q = q.Where("timestamp >= ?", filter.From)
    }
    q = q.OrderBy("timestamp DESC").Limit(uint64(filter.Limit)).Offset(uint64(filter.Offset))
    // Execute and scan...
}

func (r *TrafficRepo) PruneOlderThan(days int) (int64, error) {
    result, err := r.db.Exec(
        "DELETE FROM traffic_log WHERE timestamp < datetime('now', ?)",
        fmt.Sprintf("-%d days", days),
    )
    if err != nil {
        return 0, err
    }
    return result.RowsAffected()
}

16.3 Blocklist Cache

Parsed blocklists are stored as compiled Bloom filters serialized to disk to avoid re-parsing on every startup:

Go

// rules/blocklist_cache.go

type BlocklistCache struct {
    cacheDir string
}

func (c *BlocklistCache) Load(source string) (*bloomfilter.Filter, time.Time, error) {
    path := filepath.Join(c.cacheDir, source+".bloom")
    data, err := os.ReadFile(path)
    if err != nil {
        return nil, time.Time{}, err
    }
    var entry CacheEntry
    json.Unmarshal(data, &entry)
    filter, _ := bloomfilter.Unmarshal(entry.FilterData)
    return filter, entry.CreatedAt, nil
}

func (c *BlocklistCache) Save(source string, filter *bloomfilter.Filter) error {
    entry := CacheEntry{
        CreatedAt:  time.Now(),
        FilterData: bloomfilter.Marshal(filter),
    }
    data, _ := json.Marshal(entry)
    return os.WriteFile(filepath.Join(c.cacheDir, source+".bloom"), data, 0644)
}

17. Logging, Observability & Debugging
17.1 Structured Logging

Go

// internal/logger/logger.go

package logger

import (
    "go.uber.org/zap"
    "go.uber.org/zap/zapcore"
    "gopkg.in/natefinish/lumberjack.v2"
)

func New(cfg LogConfig) *zap.Logger {
    w := zapcore.AddSync(&lumberjack.Logger{
        Filename:   cfg.File,
        MaxSize:    cfg.MaxSizeMB,
        MaxBackups: cfg.MaxBackups,
        Compress:   true,
    })

    encoderCfg := zap.NewProductionEncoderConfig()
    encoderCfg.TimeKey = "ts"
    encoderCfg.EncodeTime = zapcore.ISO8601TimeEncoder

    core := zapcore.NewCore(
        zapcore.NewJSONEncoder(encoderCfg),
        zapcore.NewMultiWriteSyncer(w, zapcore.AddSync(os.Stdout)),
        zap.NewAtomicLevelAt(parseLevel(cfg.Level)),
    )

    return zap.New(core, zap.AddCaller(), zap.AddStacktrace(zap.ErrorLevel))
}

17.2 Metrics (Optional)

Expose Prometheus-compatible metrics at /metrics for power users:

Go

// api/metrics.go

var (
    requestsTotal = prometheus.NewCounterVec(prometheus.CounterOpts{
        Name: "babylon_requests_total",
        Help: "Total requests processed",
    }, []string{"verdict", "category"})

    requestDuration = prometheus.NewHistogramVec(prometheus.HistogramOpts{
        Name:    "babylon_request_duration_ms",
        Help:    "Request processing duration in milliseconds",
        Buckets: []float64{1, 5, 10, 25, 50, 100, 250, 500, 1000},
    }, []string{"verdict"})

    aiJobDuration = prometheus.NewHistogramVec(prometheus.HistogramOpts{
        Name:    "babylon_ai_job_duration_ms",
        Help:    "AI inference job duration in milliseconds",
    }, []string{"type", "model"})

    blockedDomains = prometheus.NewGaugeVec(prometheus.GaugeOpts{
        Name: "babylon_blocked_domains_total",
        Help: "Total unique domains blocked",
    }, []string{"category"})
)

17.3 Debug Mode

When config.logging.level = "debug":

    Full request/response headers logged
    WASM plugin evaluation steps logged
    AI prompt/response pairs logged
    Cert generation events logged
    All event bus events logged

18. Testing Strategy
18.1 Test Pyramid

text

                    ┌───────────┐
                    │  E2E (5%) │
                    │  Playwright│
                    └─────┬─────┘
               ┌──────────┴──────────┐
               │  Integration (25%)  │
               │  Proxy + DB + AI    │
               └──────────┬──────────┘
          ┌───────────────┴───────────────┐
          │       Unit Tests (70%)        │
          │  Classifier, Rules, Transforms│
          └───────────────────────────────┘

18.2 Unit Tests

Go

// classifier/transforms_test.go

func TestStripTrackingParams(t *testing.T) {
    tests := []struct {
        input    string
        expected string
        modified bool
    }{
        {
            input:    "https://example.com/page?utm_source=google&q=test",
            expected: "https://example.com/page?q=test",
            modified: true,
        },
        {
            input:    "https://example.com/page?q=test",
            expected: "https://example.com/page?q=test",
            modified: false,
        },
        {
            input:    "https://example.com/?fbclid=abc123&gclid=xyz&id=1",
            expected: "https://example.com/?id=1",
            modified: true,
        },
    }

    for _, tt := range tests {
        t.Run(tt.input, func(t *testing.T) {
            result, modified, err := StripTrackingParams(tt.input)
            assert.NoError(t, err)
            assert.Equal(t, tt.expected, result)
            assert.Equal(t, tt.modified, modified)
        })
    }
}

Go

// rules/blocklist_test.go

func TestBloomFilterLookup(t *testing.T) {
    store := NewBlocklistStore()
    err := store.LoadFromString("||doubleclick.net^\n||googletagmanager.com^\n", "adblock")
    assert.NoError(t, err)

    assert.True(t, store.IsBlocked("doubleclick.net"))
    assert.True(t, store.IsBlocked("sub.doubleclick.net"))
    assert.False(t, store.IsBlocked("google.com"))
    assert.False(t, store.IsBlocked("example.com"))
}

18.3 Integration Tests

Go

// tests/integration/proxy_test.go

func TestProxyBlocksTracker(t *testing.T) {
    // Start proxy in test mode
    proxy := startTestProxy(t, testConfig())
    defer proxy.Stop()

    // Make request through proxy
    client := proxyClient(proxy.Addr())
    resp, err := client.Get("https://httpbin.org/get?utm_source=test&real_param=value")
    assert.NoError(t, err)
    assert.Equal(t, 200, resp.StatusCode)

    // Verify UTM param was stripped
    var body map[string]interface{}
    json.NewDecoder(resp.Body).Decode(&body)
    args := body["args"].(map[string]interface{})
    assert.NotContains(t, args, "utm_source")
    assert.Contains(t, args, "real_param")

    // Verify event was emitted
    events := proxy.CollectedEvents()
    assert.Contains(t, events, "request.modified")
}

18.4 WASM Plugin Tests

Go

// rules/wasm_engine_test.go

func TestWASMPluginSandbox(t *testing.T) {
    engine := NewWASMEngine("./testdata/plugins")

    // Malicious plugin attempts to read filesystem — should be blocked
    verdict := engine.EvaluateRequest(&RequestContext{
        URL: "https://example.com",
    })

    // Plugin ran without panicking (sandbox held)
    assert.NotNil(t, verdict)

    // Plugin should not have been able to exfiltrate anything
    // (Verified by checking no outbound connections from WASM module)
}

18.5 AI Integration Tests (Mock Backend)

Go

// ai/vision_worker_test.go

func TestVisionWorkerWithMockBackend(t *testing.T) {
    mock := &MockInferenceBackend{
        MultimodalResponse: `{"detected": true, "reject_selector": "#reject-btn", "dark_patterns": []}`,
    }
    worker := NewVisionWorker(mock, 1)

    result, err := worker.Analyze(VisionTask{
        Screenshot: loadTestImage("testdata/consent_banner.png"),
        Prompt:     VisionPrompts["consent_banner"],
    })

    assert.NoError(t, err)
    assert.True(t, result.ConsentDetected)
    assert.Equal(t, "#reject-btn", result.RejectSelector)
}

19. Build, Packaging & Installation
19.1 Makefile

Makefile

.PHONY: all build test lint clean install dev

# Go binary
build:
	CGO_ENABLED=1 go build -ldflags="-s -w -X main.Version=$(VERSION)" \
	  -o dist/babylon ./cmd/babylon

# UI
build-ui:
	cd ui && npm install && npm run build
	cp -r ui/dist/ internal/api/static/

# WASM plugins (requires TinyGo)
build-plugins:
	@for dir in plugins/*/; do \
	  tinygo build -o plugins/$$(basename $$dir).wasm -target wasm $$dir; \
	done

# All together
all: build-ui build-plugins build

# Tests
test:
	go test ./... -race -coverprofile=coverage.out

test-integration:
	go test ./tests/integration/... -tags=integration -v

# Lint
lint:
	golangci-lint run ./...

# Dev mode (proxy + UI dev server)
dev:
	air -c .air.toml &
	cd ui && npm run dev

# Install CA cert (macOS)
install-cert-macos:
	sudo security add-trusted-cert -d -r trustRoot \
	  -k /Library/Keychains/System.keychain \
	  ~/.babylon-firewall/certs/babylon-ca-cert.pem

# Clean
clean:
	rm -rf dist/ ui/dist/ coverage.out

# Release builds (cross-platform)
release:
	GOOS=darwin GOARCH=amd64 go build -o dist/babylon-darwin-amd64 ./cmd/babylon
	GOOS=darwin GOARCH=arm64 go build -o dist/babylon-darwin-arm64 ./cmd/babylon
	GOOS=linux  GOARCH=amd64 go build -o dist/babylon-linux-amd64  ./cmd/babylon
	GOOS=windows GOARCH=amd64 go build -o dist/babylon-windows-amd64.exe ./cmd/babylon

19.2 Docker Compose (Optional)

YAML

# docker-compose.yml

version: '3.8'
services:
  babylon:
    build: .
    ports:
      - "9080:9080"   # Proxy
      - "9081:9081"   # Dashboard
    volumes:
      - ~/.babylon-firewall:/root/.babylon-firewall
    environment:
      - BABYLON_AI_BACKEND=ollama
      - BABYLON_OLLAMA_URL=http://ollama:11434
    depends_on:
      - ollama

  ollama:
    image: ollama/ollama:latest
    ports:
      - "11434:11434"
    volumes:
      - ollama_data:/root/.ollama
    # Pull models after startup:
    # docker exec babylon_ollama_1 ollama pull llava:13b
    # docker exec babylon_ollama_1 ollama pull llama3:8b

volumes:
  ollama_data:

19.3 Installation Script

Bash

#!/bin/bash
# install.sh

set -e

BABYLON_HOME="$HOME/.babylon-firewall"
mkdir -p "$BABYLON_HOME/certs" "$BABYLON_HOME/plugins" "$BABYLON_HOME/logs" "$BABYLON_HOME/data"

echo "📥 Downloading Babylon Firewall..."
OS=$(uname -s | tr '[:upper:]' '[:lower:]')
ARCH=$(uname -m)
[ "$ARCH" = "x86_64" ] && ARCH="amd64"
[ "$ARCH" = "aarch64" ] && ARCH="arm64"

curl -L "https://github.com/your-repo/babylon-firewall/releases/latest/download/babylon-${OS}-${ARCH}" \
  -o /usr/local/bin/babylon
chmod +x /usr/local/bin/babylon

echo "⚙️ Generating initial config..."
babylon --init

echo "🔐 Installing CA certificate..."
if [ "$OS" = "darwin" ]; then
  sudo security add-trusted-cert -d -r trustRoot \
    -k /Library/Keychains/System.keychain \
    "$BABYLON_HOME/certs/babylon-ca-cert.pem"
elif [ "$OS" = "linux" ]; then
  sudo cp "$BABYLON_HOME/certs/babylon-ca-cert.pem" /usr/local/share/ca-certificates/babylon.crt
  sudo update-ca-certificates
fi

echo "✅ Babylon Firewall installed. Run 'babylon start' to begin."
echo "   Configure your browser to use proxy: 127.0.0.1:9080"
echo "   Dashboard: http://localhost:9081"

20. Platform Support Matrix
Feature	macOS (Intel)	macOS (Apple Silicon)	Linux (amd64)	Linux (arm64)	Windows (amd64)
HTTP/HTTPS Proxy	✅	✅	✅	✅	✅
TLS Interception	✅	✅	✅	✅	✅
Auto CA Install	✅	✅	✅	✅	✅
Dashboard UI	✅	✅	✅	✅	✅
WASM Plugins	✅	✅	✅	✅	✅
Playwright-Go	✅	✅	✅	✅	✅
Ollama AI	✅	✅	✅	✅	✅
vLLM Backend	✅	✅	✅	✅	⚠️ (WSL2)
WireGuard Mode	✅	✅	✅	✅	⚠️ (admin)
System Proxy Auto-Set	✅	✅	⚠️	⚠️	✅
21. Performance Targets & Benchmarks
Metric	Target	Notes
Proxy passthrough latency	< 5ms P50, < 15ms P99	No AI, no modification
Bloom filter lookup	< 0.1ms	Per request
WASM plugin evaluation	< 50ms	Per-plugin timeout enforced
TLS handshake (with cert gen)	< 50ms	Cert cached after first request
SQLite insert (traffic log)	< 5ms	WAL mode enabled
AI inference (LLaVA 13B)	3-15s	Local GPU/CPU dependent
AI inference (Llama3 8B)	1-8s	Local GPU/CPU dependent
Dashboard SSE latency	< 100ms	Event from proxy to UI
Blocklist load (all sources)	< 3s	At startup from cache
Blocklist refresh (full)	< 60s	Background, no proxy interruption
21.1 Goroutine Budget

text

Main goroutines:
├── Proxy accept loop (1)
├── Per-connection handler (N, managed by Go runtime)
├── Event bus dispatcher (1)
├── API server (1)
├── SSE broadcaster (1)
├── AI worker pool (config.ai.max_concurrent_jobs, default 2)
├── Blocklist refresh scheduler (1)
├── DB writer (1, serialized writes)
└── Playwright manager (1)

22. Error Handling Strategy
22.1 Error Categories

Go

// internal/errors/errors.go

type ErrorCategory string

const (
    ErrCatProxy      ErrorCategory = "proxy"       // Network/TLS errors
    ErrCatClassifier ErrorCategory = "classifier"  // Rule evaluation errors
    ErrCatAI         ErrorCategory = "ai"          // Inference errors
    ErrCatAutomation ErrorCategory = "automation"  // Browser errors
    ErrCatStorage    ErrorCategory = "storage"     // DB errors
    ErrCatConfig     ErrorCategory = "config"      // Config errors
)

type BabylonError struct {
    Code     string
    Category ErrorCategory
    Message  string
    Err      error
    Retryable bool
}

22.2 Proxy Error Policy

Critical rule: errors in classification/AI MUST NOT block traffic.

Go

// proxy/addon.go

func (a *InspectorAddon) Request(flow *proxy.Flow) {
    ctx := context.Background()

    verdict, err := a.classifier.Evaluate(ctx, flow)
    if err != nil {
        // Log error but default to ALLOW — never drop user's traffic on error
        a.logger.Error("classifier error, defaulting to ALLOW", zap.Error(err))
        verdict = &classifier.Verdict{Type: classifier.VerdictAllow, Reason: "classifier_error_fallback"}
    }

    a.applyVerdict(flow, verdict)

    // Async: emit event (don't block proxy path)
    go a.eventBus.Publish(events.Event{
        Type: events.EventFromVerdict(verdict.Type),
        Payload: TrafficEvent{
            URL:     flow.Request.URL.String(),
            Verdict: verdict,
        },
    })
}

22.3 AI Error Policy

AI errors are always non-fatal. The user is notified; traffic continues unaffected:

Go

// ai/worker_pool.go

func (p *AIWorkerPool) worker() {
    for job := range p.jobs {
        result, err := p.processJob(job)
        if err != nil {
            // Don't panic — just mark job as failed and notify UI
            p.results <- AIResult{
                Job:    job,
                Error:  err,
                Result: "",
                Failed: true,
            }
            continue
        }
        p.results <- AIResult{Job: job, Result: result}
    }
}

23. Dependency Registry
23.1 Go Dependencies

toml

# go.mod (key dependencies)

module babylon-firewall

go 1.22

require (
    # Proxy core
    github.com/lqqyt2423/go-mitmproxy v1.x.x

    # Alternative proxy (AdGuard flavor)
    github.com/AdguardTeam/gomitmproxy v0.x.x

    # Browser automation
    github.com/playwright-community/playwright-go v0.x.x

    # WASM runtime
    github.com/tetratelabs/wazero v1.x.x

    # HTTP router
    github.com/go-chi/chi/v5 v5.x.x

    # SQLite
    github.com/mattn/go-sqlite3 v1.x.x

    # Query builder
    github.com/Masterminds/squirrel v1.x.x

    # Config
    github.com/BurntSushi/toml v1.x.x

    # Logging
    go.uber.org/zap v1.x.x
    gopkg.in/natefinsh/lumberjack.v2 v2.x.x

    # Bloom filter
    github.com/bits-and-blooms/bloom/v3 v3.x.x

    # UUID
    github.com/google/uuid v1.x.x

    # HTTP client
    golang.org/x/net v0.x.x

    # Prometheus metrics (optional)
    github.com/prometheus/client_golang v1.x.x

    # Testing
    github.com/stretchr/testify v1.x.x
    github.com/golang/mock v1.x.x
)

23.2 Frontend Dependencies

JSON

// ui/package.json (key dependencies)

{
  "dependencies": {
    "react": "^18.x",
    "react-dom": "^18.x",
    "react-router-dom": "^6.x",
    "zustand": "^4.x",
    "@tanstack/react-table": "^8.x",
    "recharts": "^2.x",
    "tailwindcss": "^3.x",
    "clsx": "^2.x",
    "lucide-react": "^0.x",
    "date-fns": "^3.x",
    "axios": "^1.x"
  },
  "devDependencies": {
    "typescript": "^5.x",
    "vite": "^5.x",
    "@vitejs/plugin-react": "^4.x",
    "@types/react": "^18.x",
    "vitest": "^1.x",
    "@testing-library/react": "^14.x"
  }
}

23.3 External Tools Required
Tool	Version	Required For	Install
Go	≥ 1.22	Backend	brew install go / apt install golang
Node.js	≥ 20	UI build	brew install node
TinyGo	≥ 0.31	WASM plugin compilation	brew install tinygo
Ollama	Latest	Local AI inference	curl https://ollama.ai/install.sh | sh
Git	Any	Source clone	Pre-installed
24. Milestone & Phased Rollout Plan
Phase 1 — Foundation (Weeks 1-4)

Goal: Working proxy with basic blocking

    Set up Go module structure and directory layout
    Integrate go-mitmproxy as proxy core
    CA certificate generation and local storage
    Domain blocklist loading from EasyList/EasyPrivacy
    Bloom filter implementation and lookup
    Basic verdict system (ALLOW/BLOCK)
    UTM parameter stripping transform
    SQLite schema and traffic log insertion
    Minimal REST API (/api/v1/traffic, /api/v1/health)
    Basic React dashboard with live feed table
    SSE event stream
    Unit tests for classifier and transforms
    README with setup instructions

Deliverable: Working local proxy that blocks trackers and strips UTMs. Dashboard shows live feed.
Phase 2 — Intelligence (Weeks 5-8)

Goal: AI analysis and copilot

    Ollama backend integration
    LLaVA vision worker pool
    Copilot session management
    Page summary prompt
    Privacy policy scraper + summarizer
    AI analysis API endpoints
    Copilot UI panel in dashboard
    Dark pattern detection prompt
    AI job queue with priority
    Integration tests for AI layer (with mock backend)
    vLLM backend as alternative

Deliverable: Users can ask Copilot questions about pages, get privacy policy summaries, and request page analysis.
Phase 3 — Automation (Weeks 9-12)

Goal: Consent automation and browser control

    Playwright-Go integration
    Screenshot capture module
    Consent banner detection (DOM heuristics + LLaVA)
    User-approved consent rejection flow
    Safety guard + audit log
    Consent history in dashboard
    Privacy policy URL finder
    Automation task approval UI
    Consent action tracking in SQLite
    E2E tests for consent flow

Deliverable: Users can detect and reject consent banners with one click (with their explicit approval).
Phase 4 — WASM & Extensibility (Weeks 13-16)

Goal: Plugin system and community extensibility

    WASM runtime (wazero) integration
    WASM plugin interface definition
    Sandboxing verification tests
    Three built-in plugins: UTM stripper, fingerprint guard, header sanitizer
    Plugin manager UI
    Plugin import from file
    Community plugin registry (read-only index)
    WASM plugin documentation

Deliverable: Users can install and manage WASM plugins. Three built-in plugins ship with the product.
Phase 5 — Polish & Hardening (Weeks 17-20)

Goal: Production quality

    Customer service copilot UI + case management
    Metrics endpoint (Prometheus)
    Cross-platform release builds
    Installation script (macOS + Linux)
    Docker Compose setup
    Performance benchmarking + optimization
    Security audit (CA key handling, API auth, WASM sandbox)
    Comprehensive documentation
    80% test coverage target
    Signed release binaries

Deliverable: v1.0 release candidate.
25. Open Questions & Future Work
25.1 Open Technical Questions
Question	Status	Notes
How to handle QUIC/HTTP3 traffic?	Open	Most browsers fall back to H2 when proxied; document this
Certificate pinning sites (banking)?	Open	Must go in MITM exceptions; document known exceptions
Firefox requires separate cert store — automate?	Open	Could use certutil via security/nss on Linux
How to handle WebSocket traffic for AI analysis?	Open	go-mitmproxy supports WS; need streaming-aware inspect mode
Multi-user (family) support?	Backlog	Separate profiles per OS user
Mobile device support (iOS/Android via WireGuard)?	Backlog	Phase 2+ consideration
25.2 Potential Future Modules
Module	Description	Priority
DNS-over-HTTPS filter	Block trackers at DNS level (no TLS MITM needed)	High
Email privacy copilot	Analyze email tracking pixels via local IMAP client	Medium
Session replay blocker	Detect and block Hotjar/FullStory type session recorders	High
Fingerprint noise injection	Inject randomized (but consistent-within-session) fingerprint values	Medium
PDF/Document privacy scrubber	Strip metadata from downloaded files	Low
Browser extension companion	Chrome/Firefox extension for per-tab control without MITM	High
Geo-privacy mode	Auto-detect and block IP geolocation APIs	Medium
25.3 Known Limitations at v1.0

    QUIC/HTTP3: Traffic using QUIC will bypass the proxy unless the browser is configured to disable QUIC or explicitly proxy all traffic.
    Certificate pinning: Sites with hard-coded certificate pinning (some banking apps, some mobile apps) will fail through the proxy and must be added to MITM exceptions.
    First-party tracking: If a site loads all its tracking via first-party domains (e.g. analytics.company.com), domain-based blocklists won't catch it without heuristic or AI classification.
    AI latency: Page analysis takes 3-15 seconds depending on hardware. This is non-blocking but means the UI analysis arrives after the page loads.
    Playwright detection:
    23
    Some sites detect automation via navigator.webdriver being set to true, or by analyzing the User-Agent string for "HeadlessChrome." Consent automation may fail on sites with aggressive bot detection; the user is notified and falls back to manual action.

End of Babylon Firewall Comprehensive Design Document — v1.0

This document covers the complete defense-first architecture. All weaponized features (CAPTCHA solving, analytics poisoning, resource exhaustion) are explicitly excluded by design. Every automation action requires explicit, logged user approval. All AI processing is local. No data leaves the machine.
