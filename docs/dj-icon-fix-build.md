# DJ_icon_fix image builds

Merge `upstream/main` into `main`, then merge `main` into `DJ_icon_fix`. Preserve this branch’s custom icons and splash assets when resolving conflicts. Push `DJ_icon_fix` to trigger `.github/workflows/docker-build.yaml`.

## Recover a disabled fork

If a push creates no run and manual dispatch returns HTTP 422 (`Actions has been disabled for this repository`), check the fork’s **Actions tab**, even if GitHub reports `enabled: true` and the workflow is `active`.

1. Sign in as a maintainer and open [Actions](https://github.com/David-Zeng/open-webui/actions), not Settings → Actions → General.
2. If you see **Workflows on this fork have been disabled**, review the workflows and click **I understand my workflows, go ahead and re-enable them**. This applies to the fork, not just the image build.
3. Check for an existing run for the intended commit. If none exists, dispatch once and watch the returned run ID:

```bash
repo=David-Zeng/open-webui
gh run list -R "$repo" -b DJ_icon_fix -L 3 --json databaseId,headSha,status,conclusion
gh workflow run docker-build.yaml -R "$repo" --ref DJ_icon_fix
gh run watch RUN_ID -R "$repo" --exit-status
```

Check **merge-main-images → Inspect image** for `ghcr.io/david-zeng/open-webui:DJ_icon_fix` and both `linux/amd64` and `linux/arm64`. The slim jobs upload digests but this workflow does not publish a combined slim tag.

## Verified recovery — 2026-12-23 UTC

Resetting repository Actions permissions through the API did not clear the fork restriction. Confirming in the Actions tab restored dispatch. [Run 51233242335](https://github.com/David-Zeng/open-webui/actions/runs/51233242335) built `fef653814` in 11m 47s. All five jobs passed. The standard multi-platform image digest was `sha256:4d2fbe38bb515216009d082b99f49bbb7705fb95e345d68c331cc14fb0fe4b6a`. No deployment was performed.
