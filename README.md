# 🧠 DistriMedQA-Cluster

A distributed medical question-answering system simulating a robust cluster setup across 6 nodes. It uses ZeroMQ for network communication and runs real-time Causal LM generation utilizing `facebook/opt-1.3b`. I built this specifically to figure out how orchestrated backend inferences actually work when dealing with massive datasets and hardware limitations on smaller nodes.

---

## 🚀 Project Overview

This is no longer a mockup! After fighting memory leaks for weeks, it's finally running stable distributed execution:
- **Server**: Orchestrates training, fires broadcast instructions, aggregates result channels.
- **Clients (x6)**: Loads `opt-1.3b` in causal LM mode. They pull tokenized tensors, run training batches, and serve inference.
- **Frontend**: A minimal but effective HTML/JS dashboard that uses standard async polling.

---

## 🛠️ Iteration History & Developer Traces

Here lies the graveyard of previous iterations. Left these notes here mostly for myself so I don't repeat the same mistakes.

*   **v0.1**: Setup basic REQ/REP with ZeroMQ. The sockets kept blocking indefinitely. Switched architecture to PUSH/PULL.
*   **v0.2**: Wrote the first client loop `client.py`. Used a dummy `distilbert-base-uncased` sequence classifier just to test if the sockets send data correctly.
*   **v0.3**: Added `server.py` to manage 6 IPs. It was dropping messages fast without sleeps; patched with wait loops.
*   **v0.4**: Trying to load real data into `datasets`. Built `medical_qa.csv` dummy struct.
*   **v0.5**: Initialized the frontend `index.html`. Looks ugly, but buttons work. No API yet.
*   **v0.6**: Actually tried switching to Text Generation. Distilbert classification code was useless for actual Q&A context. 
*   **v0.7**: Swapped out for `facebook/opt-1.3b`. *NOTE:* OOM errors immediately locally! Batch sizes had to drop to 4.
*   **v0.8**: Found out `opt-1.3b` tokenizer doesn't have a `pad_token`. It crashed the whole training loop. Finally hacked it by mapping `eos_token` to `pad_token`. 
*   **v0.9**: Wrote `DataCollatorForLanguageModeling` implementation. The prompt template `Question: ...\nAnswer:...` finally yields coherent replies.
*   **v1.0**: Training actually completed on 6 nodes without dropping sockets! 
*   **v1.1**: Added inference pipeline generator wrapper to `client.py`. 
*   **v1.2 (Current)**: Added confidence scoring logs, UI polishes. It's stable.

---

## ⚙️ System Specs
- 🧠 **Model**: `facebook/opt-1.3b` (Swapped this from the earlier BERT prototypes).
- 🌐 **Communication**: ZeroMQ PUSH/PULL / REQ
- 🖥️ **Clients**: Set up for 6 nodes. (Change IPs in server run args)
- 🧾 **Dataset**: Simulating over 20MB of custom medical prompt data.

## 📁 Repository Structure
```bash
DistriMedQA-Cluster/
├── client.py              # Loads Causal LM, manages training context 
├── server.py              # CLI cluster orchestrator
├── test.py                # Direct injection testing
├── index.html             # Visualization UI
├── server_debug.log       # Output stream traces
└── README.md              # You are here
```

## 🛠️ How to Run

### 1. Requirements
```bash
pip install transformers datasets torch pyzmq
```

### 2. Client Setup
Boot this on the individual client IPs.
```bash
python client.py --port 5555 --server_ip <your-server-ip>
```

### 3. Server
Kick off the orchestration logic.
```bash
python server.py --client_ips 192.168.1.101 192.168.1.102 ...
```

## 🐛 Known Quirks
- Takes forever to load `opt-1.3b` weights on standard disk IO.
- The pipeline inference strips the prompt out manually; sometimes it cuts off randomly if `max_new_tokens` is too low.

## 📄 License
MIT License.
