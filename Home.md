Welcome to the DeepRC wiki!
=======================

This project aims for gathering most suitable algorithms of controlling rc car(Classic control, RL, Im.Learning) in different environments.

## Training
* Collect drive samples from Unity simulator or download this test [dataset](https://www.dropbox.com/s/h2lkl44zlgu9804/data.zip?dl=0) and unzip it to data folder in current dir.

* run ```python ./rc_car/train.py --path-to-training-data data/driving/ data/driving_2 data/driving_3 data/driving_4 --model-type=cnn --model=linear_shuffle --hyperparam-file=rc_car/train_conf.json ```

or in docker

* ```docker run -it --gpus all -v "$(pwd)/data:/data" -v "$(pwd)/tb_logs:/workspace/tb_logs" -v "$(pwd)/rc_car/train_conf.json:/train_conf.json" --rm --name rc-car-runner --ipc=host rc-car-runner /bin/bash -c "python /car/rc_car/train.py --path-to-training-data /data/driving/ /data/driving_2 /data/driving_3 /data/driving_4 --model-type=cnn --model=linear_shuffle --hyperparam-file=/train_conf.json"```


Training logs can be accessed via tensorboard
```
tensorboard --logdir=tb_logs
```

## Running

* Train or download sample weights from [weights](https://www.dropbox.com/s/aqanco2ji308prf/linear_shuffle.pt?dl=0)

* ```python rc_car/run.py --sim-path=/home/robot/DonkeySimLinux/donkey_sim.x86_64 --save-logs=True --model=tb_logs/linear_shuffle/linear_shuffle.pt --model-type=cnn```

or in docker

* ```docker run -it --gpus 'all,"capabilities=graphics,compute,utility,video"' -v /tmp/.X11-unix:/tmp/.X11-unix -e DISPLAY=$DISPLAY -v "$(pwd)/data:/data" -v "$(pwd)/tb_logs:/workspace/tb_logs" -v "$(pwd)/logs:/workspace/logs" --rm --name rc-car-runner --ipc=host rc-car-runner /bin/bash -c "python /car/rc_car/run.py --sim-path="/car/DonkeySimLinux/donkey_sim.x86_64" --save-logs=True --model=tb_logs/linear_shuffle/linear_shuffle.pt --model-type=cnn"```

## Viewing tracks 
After model ran on particular track, logs from that model are saved into ./logs/ directory. You can view them via 
```
python rc_car/plot/plotting.py --log-file=./logs/recorded_data/path_to_logfile.json
```

Example of the log can be seen below
![Path log](https://github.com/AlexKaravaev/DeepRC/blob/master/media/agent_path.png?raw=true "Example of agent path")
