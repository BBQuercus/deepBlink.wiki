## Content

* [Where can I find deepBlinks pre-trained models](#Where-are-deepBlinks-pre-trained-models)
* [A strange wandb folder appears after every run?](#a-strange-wandb-folder-appears-after-every-run)


## Questions

#### Where are deepBlinks pre-trained models

All datasets and models are available on figshare. Feel free to download them and use them to your liking.

#### A strange wandb folder appears after every run?

[Wandb](http://wandb.com) is a tool used to track deep learning runs. Unfortunately, deepBlink imports wandb by default which triggers a creation of a folder on their end. They informed us that folder creation will be removed soon.