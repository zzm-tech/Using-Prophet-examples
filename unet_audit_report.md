## Project Codebase DNA

| Component | Percentage |
| :--- | :--- |
| Python | 60% |
| Jupyter Notebook | 40% |

## The Graveyard of Bugs

- [ ] Dependency Hell: `AttributeError: module 'h5py' has no attribute 'File'` indicating incompatibility with newer h5py versions.
- [ ] Keras API Changes: `TypeError: ('Keyword argument not understood:', 'input')` due to deprecated argument names in Model initialization.
- [ ] Image Saving Errors: `cannot write mode F as PNG` occurring when attempting to save floating-point arrays directly as images.
