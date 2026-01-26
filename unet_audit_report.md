## Project Codebase DNA

| Component | Percentage |
| :--- | :--- |
| Python | 60% |
| Jupyter Notebook | 40% |

## The Graveyard of Bugs

- [ ] Critical `TypeError: ('Keyword argument not understood:', 'input')` failure in model initialization due to deprecated Keras 1.x API.
- [ ] `AttributeError: module 'h5py' has no attribute 'File'` blocking data loading, requiring h5py downgrade or code update.
- [ ] `InvalidArgumentError: Incompatible shapes` mismatch ([2,256,256,1] vs [0,256,256,1]) occurring during image mask generation validation.
