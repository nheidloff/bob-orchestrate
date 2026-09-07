# bob-orchestrate

The repo contains customizations of IBM Bob for IBM watsonx Orchestrate.

## Setup

```bash
# install watsonx Orchestrate Developer Edition https://developer.watson-orchestrate.ibm.com/developer_edition/wxOde_setup
python3.12 -m venv venv
source venv/bin/activate
pip install --upgrade ibm-watsonx-orchestrate==2.9.0

ln -s /your-local-directory /Users/Shared/orchestrate
# e.g. ln -s /Users/niklasheidloff/Desktop/orchestrate /Users/Shared/orchestrate

orchestrate server start --env-file=./.env -i --with-connections-ui
orchestrate env activate local

orchestrate chat start
open http://localhost:3000/
open http://localhost:3412/connectors
```

## Usage

'Plan - watsonx Orchestrate' for planning.

'Code - watsonx Orchestrate' for coding.

'Advanced' for run-wxo-agent and debug-wxo-agent skills.