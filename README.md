# sorting space rings into 3 types

when one galaxy sits in front of another, its gravity bends the light from the one behind it into a ring. dark matter leaves tiny marks in that ring. i trained a small model to look at a ring and say which type it is.

![example rings](rings.png)

## results

it gets **88%** right on 615 pictures it never trained on.

| type | right | AUC |
|---|---|---|
| no clumps | 193 of 197 | 0.993 |
| vortex | 164 of 203 | 0.975 |
| small clumps | 184 of 215 | 0.941 |

![roc curve](roc.png)

it's worst at small clumps. when the clumps are tiny, the ring just looks plain.

the full story is in [rings.ipynb](rings.ipynb): the code, what i tried, a crash i had to figure out, and what's still not great.

## run it

```bash
pip install torch numpy pyarrow huggingface_hub matplotlib scikit-learn jupyterlab
jupyter lab rings.ipynb
```

it downloads the pictures by itself. they are simulated, and come from the [DeepLense Model II dataset](https://huggingface.co/datasets/DeepLense/gravitational-lensing-model-ii).

## about this

i'm new to ml and this is practice.
