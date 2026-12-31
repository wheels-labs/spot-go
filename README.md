# spot-go

Change a small Go app, push it, and let CI test it and build its image: a spot for
[wheels](https://github.com/wheels-labs/wheels).

| | |
|---|---|
| `dev` | a VM with Docker, from [`vm-docker`](https://github.com/wheels-labs/vm-docker): 2 CPUs, 2 GiB |
| the repo `go` | a copy of [`app-go`](https://github.com/wheels-labs/app-go), in the platform's Gitea, for this session only |
| the persona `dev` (called as the VM) | who you are in git: it may push to the repo |
| the service `go` | port 8080 of the VM `dev`, open to your home network, for the app's page |

It needs `wheels` v0.10.0 or newer, and the platform with CI on: `platform: {ci: true}` in `~/.config/wheels/config.yaml`, then
`wheels platform start`.

## 1. Start

```bash
wheels spot start go --name demo
wheels spot shell demo --as dev
```

## 2. Change the app

In the VM:

```bash
git clone https://git.<domain>/demo/go.git && cd go
sed -i 's/Hello from Wheels!/Hello from me!/' main.go
sudo docker build --target test .   # runs the tests, as CI will
git commit -am "Greet from me"
git push
```

`wheels spot status demo`, on your machine, shows the repo's address with your domain. git is already
`dev`: it has the credential, and your commit has its name. The VM has no Go: the tests run in a stage of the
app's `Dockerfile`, and the build fails when one of them does.

## 3. See CI

On your machine:

```bash
wheels spot ci demo go      # the last runs, each with its page in Gitea
```

CI runs the tests, and only when they pass it builds the image and puts it in the session's registry. A run
takes about three minutes.
[`.gitea/workflows/ci.yaml`](https://github.com/wheels-labs/app-go/blob/main/.gitea/workflows/ci.yaml) in
the repo says how.

## 4. Run the image

When the run has passed, in the VM:

```bash
~/run-app                   # pulls the newest image and runs it, in place of the one before
```

It says the version that runs: the commit you pushed. Before the first run has passed there's no image,
and it says so.

## 5. Open the page

On your machine:

```bash
wheels spot services demo   # the row of go has the server and the port, such as server:20001
```

Open `http://<server>:<port>/` in your browser. **There's no login:** anyone in your home network who
reaches the server can see the page.

`wheels spot open demo go` opens it for you too, through `wheels serve`, at a `localhost` address with your
own login. To keep the page to yourself, `wheels spot open demo go --to me` takes the server's port away;
`wheels spot open demo go --to network` gives the home network one again. `wheels spot close demo go`
closes the service altogether.

## 6. Go on

- **Break it:** change `/healthz` in `main.go` to `/health` and push. The tests fail, there's no new image,
  and the page stays as it was.
- **Do it again:** each push to `main` that passes gives an image, and `~/run-app` runs it.

## 7. Clean up

```bash
wheels spot repos export demo ~/work   # to keep your commits
wheels spot destroy demo               # asks first: it deletes the repo and its images too
```
