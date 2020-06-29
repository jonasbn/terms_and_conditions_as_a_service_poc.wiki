# Development Notes

## How to get the `cpanfile.snapshot` from the image.

```bash
$ docker run \
  --rm \
  --name tac_as_poc-shell \
  -it \
  jonasbn/tac_as_poc \
  shell
$ docker cp tac_as_poc-shell:/usr/src/app/cpanfile.snapshot ./cpanfile.snapshot
```