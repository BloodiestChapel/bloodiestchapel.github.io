---
title: "Starting on my IaC Journey"
date: 2026-08-21
draft: false
tags: ["homelab", "IaC", "opentofu", "Ansible", "docker", "linux"]
description: "Sharing my thoughts on how to apply my software development knowledge to my homelab through infrastructure as code and how it could help with job prospects."
cover:
    image: "/images/banner_ansible.png"
    alt: "Banner"
    relative: false
---
# Foreword

Before anyone gets on me, I know this has been a thing for a while. I've heard about `Ansible` playbooks ever since I got interested in `Docker`, `Docker Compose`, and `Kubernetes`. The difference is I never really thought it was useful to me. It always seemed a bit overly complicated compared to what I was using my homelab for which was mostly a cost saving venture, i.e. no-subscription/self-hosted alternatives to things which we do genuiniely use a lot like `Actual Budge`t instead of `YNAB`, `Mealie` instead of `AnyList`, and `TrueNas` instead of `Google Drive` *(hoping no drives die while the costs are so high for everything 🤞)*.

That was before I started thinking of things differently. This homelab has become a huge source of knowledge and people (who make much more money than I do) come to me with questions regarding what was just discussed. It was then I realized I'm pretty good at this and that this could be a lovely middle ground between the IT field which I have found myself stuck in and my dream of actually using the degre I paid so much money for *(HAHAHAHAHA STUDENT DEBT 🙃)*. 

Let me elucidate my plan here for any and all who wish to listen.

# The Plan

While job searching, which is a completely different topic which I will elaborate on in a different post later, I kept coming across development jobs which don't require a lot of experience and I kept either getting ghosted or I would get denials. Instead of feeling bas for myself I turned inwards and thought, ***"Ok, maybe my expeience gap is too high right now for hiring managers, but I want to do what I went to school for, so what would bridge the gap?"***

That's when I discovered things like `Terraform`, `OpenTofu`, and `Ansible`. Things which almost sound like system administration, but act like code. This seems like a perfect kind of tool for me since I'm used to looking at code and working with software development workflows, but more to do with the actual deployment of hardware/services.

My general plan now is to find some cheap hardware, maybe a Lenovo mini PC or 3 with a PCIE slot and a 2.5Gbe switch, and spin up a new kubernetes cluster with OpenTofu and passing the deployment of actual services off to `Ansible` while a `Github Actions` pipeline lints/validates the IaC and the applies on merge.

# The Hiccups

The issues with this plan mostly revolve around my inexperience with `Ansible` and `OpenTofu`, but considering how relentless I can be when I want something, I do not forsee that being a huge issue. The logical conclusion to this is I learn a lot after screwing things up for a month or two then realizing I was torturing myself the entire time, trying it again, and making everything work in a fraction of the time. 

Another issue is the cost of hardware nowadays. The same Lenovo mini PC I bought over 2 years ago with an `Intel I5 7500T` costs more than double the cost now and if it doesn't, it's because it's stripped down and no longer useful because the other parts would again, cost over double what they used to. Hopefully this 8 month long storm will be over soon and we can take a more reasonable approach to AI.

# Let's Dive In

While this may be a huge undertaking, I think this will be a big boon for my career even if it is only in a homelab environment. Even if it doesn't help with anything in my homelab, it will at the very least, satiate my unending hunger for more knowledge. Let's do this.