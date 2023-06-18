- start with a spaCy project to simplify scripts
  - preprocess
    - converts .csv to .spacy files
  - train
    - runs the epochs
  - evaluate
    - runs the eval command 
- if we need more control to track data and model versions, adopt DVC with a data registry
  - store the data remotely
  - run the same pipeline as above 
- if we need to track the performance based on different data and model versions, try running DVC experiments
  - try to tie the new model version metrics to the data versions used to train it 
- if we need more control over experiments and detecting data/model drift, adopt evidently.ai or neptune


___

- track versions in data as new data is added (DVC)
- when a new version of data is added, retrain the model and output a new one (DVC)
- track metrics in data -> model versions (DVC)
- detect model drift (evidently, neptune)

dvc repro / exp run are pretty much the same

use a git pipeline like GitHub Actions/GitLab to run the dvc pipeline when commits are pushed

Note that [spacy project](https://spacy.io/api/cli#project) doesn’t compile any dependency graphs based on the dependencies and outputs, and won’t re-run previous steps automatically. For instance, if you only run the command train that depends on data created by preprocess and those files are missing, spaCy will show an error – it won’t just re-run preprocess. If you’re looking for more advanced data management, check out the [Data Version Control (DVC) integration](https://spacy.io/usage/projects#dvc). If you’re planning on integrating your spaCy project with DVC, you can also use outputs_no_cache instead of outputs to define outputs that won’t be cached or tracked.

https://towardsdatascience.com/data-version-control-for-the-modern-data-scientist-7-dvc-concepts-you-cant-ignore-bb2433ccec88

https://thenewstack.io/refresh-your-stale-machine-learning-models-with-dvc/

https://thenewstack.io/refresh-your-stale-machine-learning-models-with-dvc/

https://kapernikov.com/how-to-use-dvc-to-experiment-with-data-and-annotated-datasets/

https://explosion.ai/blog/spacy-v3-project-config-systems