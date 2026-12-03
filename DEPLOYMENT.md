# XEMEX.AI deployment notes

## Web application dependencies

Render should install `requirements.txt`. PyTorch is intentionally not part
of that file because the Gradio web application does not import the neural
network module during normal startup.

## Optional neural network

Install `requirements-neural.txt` only in an environment that needs to
load, train, or run `xemex_neural_network.py`.

The saved checkpoint `xemex_neural_model.pt` is not included in this
repository. Rebuilding the Python class does not restore trained weights.

## Memory and account isolation

The current application stores one shared memory record in Supabase
(`ai_brain`, ID `1`) and uses a local JSON file as a fallback. It is not
a multi-account memory system. Do not expose this deployment to multiple
untrusted users until authentication, per-user memory storage, and
database row-level security have been implemented and configured.

The chat code now stores a name only when a user explicitly writes
"My name is ..." or "Please call me ...". This does not create a login
system or guarantee that Gradio restores a prior browser session.
