# Release webhook

Set the repository Actions secret `RELEASE_WEBHOOK_URL` to your Discord
channel's HTTPS webhook URL. Whenever a release or prerelease is published,
GitHub Actions posts the tag and, under **What changed**, the release notes
written by hand, with link previews disabled. Keep them a quick summary of the
changes; the changelog has the details.

The sections that GitHub's *Generate release notes* adds, **What's Changed**
(this repository's pull requests) and **New Contributors**, are left out: they
list edits to this repository, not changes to the firmware.

Notes that would exceed Discord's message limit are attached as a Markdown
file. If the notes end with this repository's GitHub comparison URL (including
GitHub's generated **Full Changelog** footer), the action posts it separately
after the notes so Discord can preview it. Saving a draft or pushing a tag
alone does not send a webhook.
