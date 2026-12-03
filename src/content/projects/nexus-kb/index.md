---
title: Nexus KB
tagline: Trace a kernel patch from its first email to mainline.
description: Nexus KB indexes the Linux kernel mailing lists and keeps track of what happened to each patch after it was posted.
status: maintained
artwork: project
startedOn: "2025-09-01"
publishedAt: 2026-12-02T00:00:00Z
cover:
  image: ./thread-list.png
  alt: The Nexus KB thread list, with list filters, search, and recent kernel patch threads tagged by mailing list.
links:
  - label: Open app.nexus-kb.com
    url: https://app.nexus-kb.com
  - label: Source on GitHub
    url: https://github.com/nexus-kb/nexus
steps:
  - Mirror lore every four hours
  - Thread the replies
  - Group each series’ versions
  - Match patches to commits
features:
  - label: Lineage
    title: Every version of a patch series in one place
    description: Each revision of a series, RESENDs included, gets a tab on one page, even when the subject changed between versions. Each tab says whether that version made it into mainline and, if it did, the first release that shipped it.
    image: ./lineage.png
    alt: Patch lineage tabs for four versions of a btrfs fix, with v2 marked as merged and first included in v7.3.
  - label: Commits
    title: From a commit hash back to the discussion
    description: Paste a hash from git log and Nexus lists the emails that submitted that change, found by patch ID, along with the stable backports that failed to apply. About 1.4 million mainline commits are matched this way.
    image: ./commit.png
    alt: A mainline btrfs commit first included in v7.3, listed with its v2 patch, the RESEND, and four failed stable backports.
  - label: Threads
    title: The review, in the order it happened
    description: Replies sit under the message they answer, so you can see which patch in a series drew the objection and collapse the ones you’ve read. Search takes subject, author, and date ranges across all ten lists.
    image: ./thread-tree.png
    alt: A ten-patch ocfs2 series with each patch indented under the cover letter and Christoph Hellwig's reply under patch 3.
relatedWriting:
  - nexus-kb-announcement
---

Nexus KB mirrors ten lists from lore.kernel.org, including LKML, BPF, netdev, and linux-mm. Egor Lukiyanov and I started it in 2025 while reading the eBPF list for our research, after one too many afternoons spent clicking between versions of the same series on lore.
