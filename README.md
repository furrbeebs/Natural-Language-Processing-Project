## Setup

Run the following to setup your virtual environment from the root directory 
```
python -m venv venv
```
Activate it:
```
 # Windows
 \venv\Scripts\activate 

 # macOS / Linux
 source venv/bin/activate 

```

Install the dependencies:
```
pip install -r requirements.txt
```

Altenative: direct `pip install`:
```
pip3 install torch transformers numpy matplotlib pandas tqdm ipykernel requests einops
```

To deactivate the virtual environment:
```
deactivate
```