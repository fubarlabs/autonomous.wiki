Welcome to the autonomous wiki!


* collected data is smaller than models data set that could cause some training issues
* The windows is cropped in the middle and doesn't see obstacles at the right moment
* Position camera less pointing to ground

Explanation of the car model:
[Dan Does Data: Self Driving Car Model](https://www.youtube.com/watch?v=meU1fXXIAOQ&list=PLFxrZqbLojdJIMff4WzpXpk1G2pEa3jAb)

Papers for review:
* The DAVE network,  http://images.nvidia.com/content/tegra/automotive/images/2016/solutions/pdf/end-to-end-dl-using-px.pdf

## Data Format:
Python Development:

[Python Best Practices (Digested)](https://gist.github.com/sloria/7001839)

[PEP8](https://www.python.org/dev/peps/pep-0008/)

[PEP20](https://www.python.org/dev/peps/pep-0020/)


## Data Examples:
[Otto Tractor Bay Area Makerfaire 2017](https://drive.google.com/drive/folders/0B0sbp5DfsT08bl9fNlB2dGdSMHc?usp=sharing)

## Suggested Development Environment(s)
[Developer Setup Suggestions (Atom)](https://www.youtube.com/watch?v=DjEuROpsvp4&t=1149s)

## Date Read Example Code:
```python
import numpy as np
import matplotlib.pyplot as plt
a = np.load("imgs_2017-05-15_22:13:47.npz")
a.keys()
b = a['arr_0']
b.shape
plt.ion()
plt.imshow(b[0].transpose(1,2,0))
b[0]
```

## Installation Documentation

[TX2 Installation] (https://github.com/fubarlabs/autonomous/blob/master/installation.md)
[Raspberry PI Installation TBD]

### Enable Raspberry PI USB Camera

Add Video for Linux 2 (v4l2) to the PI:
```bash
sudo apt-get install v4l-utils
```

Add USB video camera kernel module

```bash
sudo modprobe bcm2835-v4l2
```