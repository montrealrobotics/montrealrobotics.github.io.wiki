
Current maintainer: Liam


## Prerequisistes and Setup

Our group website uses [Jekyll](https://jekyllrb.com/). Don't be too intimidated. This is just a way of writing websites mostly in Markdown (which is way easier than raw html - although you still may write html if you like) and making life easier by having some custom templates and variables that can get propagated around and reused. 

To get started you should follow the [jekyll quickstart instructions](https://jekyllrb.com/docs/). Don't bother following the part where you create a new website if you don't want to. We have our website already. 

In order to update it, you should clone it locally onto your computer:

    git clone git@github.com:montrealrobotics/montrealrobotics.github.io.git --recurse-submodules

You need the `--recurse-submodules` part because the "website assets" are actually a [git submodule](https://git-scm.com/book/en/v2/Git-Tools-Submodules) - this is just a way of having a repo inside a repo. This way we can reuse the assets in other places. More on this later. 

Then enter the `montrealrobotics.github.io` directory. 

From there type:

    make install
    
You will install all of the `Gems` that we use. 

## Workflow for Updating

You can view the website on your local computer by typing:

    make serve

and then pointing your browser to [http://localhost:5000](http://localhost:5000). If you changed the port in the Makefile of course you should also change it in the URL. I usually have one command line tab that is just serving the website. It will get automatically regenerated if you make any changes to the files.

The website is hosted on Github with [Github Pages](https://pages.github.com/) and there is a `CNAME` record that specifies the URL that we have registered, which is [montrealrobotics.ca](montrealrobotics.ca). That means that pushing to github automatically updates the website (you may have to wait a minute or so for the hooks to take effect). For this reason you should also always view your changes locally before pushing them to Git. 

The default branch of the website repo is `source` but the branch that is actually hosting the website is `master`. You should only make changes to the `source` branch (anything you change on master will eventually get overwritten anyways).

Once you have made your changes to `source` your should commit and push them to git and then run:

    make deploy
    
This calls a script that builds the website on the `master` branch and pushes it. 

A lot of the website data is not stored in markdown files, but actually in easier to use [YAML files](https://en.wikipedia.org/wiki/YAML), which is just a way of storing structured text. These files are parsed and used to generate the content on the pages. 

## Common Things to Edit

### Adding a person

Edit the file [`_data/people.yml`](https://github.com/montrealrobotics/montrealrobotics.github.io/blob/source/_data/people.yml) and add another block anywhere that looks like this:

```yml
liam:
    display_name: "Liam Paull"
    webpage: "http://liampaull.ca"
    github: liampaull
    image: /img/people/liam.jpg
    role: faculty
```

Please add a picture, too. Just commit it to the `/img/people` directory. 


### Adding a new paper

For your new paper to show up [on the publications page](https://montrealrobotics.ca/publications/), you simply need to add it to [the /_bibliography/papers.bib](https://github.com/montrealrobotics/montrealrobotics.github.io/blob/source/_bibliography/papers.bib) file. This is just like a normal .bib entry, except you can also add other things like links to code slides etc. Here's an example:

```
@inproceedings{mu2016iros,
  title={Slam with objects using a nonparametric pose graph},
  author={Mu, Beipeng and Liu, Shih-Yuan and Paull, Liam and Leonard, John and How, Jonathan P},
  booktitle={IEEE/RSJ International Conference onnIntelligent Robots and Systems (IROS)},
  year={2016},
  month={Oct},
  image = {papers/mu2016iros.png},
  arxiv = {1704.05959},
  video = {https://www.youtube.com/watch?v=gOwMiFlj8KU},
  abstract = {Mapping and self-localization in unknown environments are fundamental capabilities in many robotic applications. These tasks typically involve the identification of objects as unique features or landmarks, which requires the objects both to be detected and then assigned a unique identifier that can be maintained when viewed from different perspectives and in different images. The data association and simultaneous localization and mapping (SLAM) problems are, individually, well-studied in the literature. But these two problems are inherently tightly coupled, and that has not been well-addressed. Without accurate SLAM, possible data associations are combinatorial and become intractable easily. Without accurate data association, the error of SLAM algorithms diverge easily. This paper proposes a novel nonparametric pose graph that models data association and SLAM in a single framework. An algorithm is further introduced to alternate between inferring data association and performing SLAM. Experimental results show that our approach has the new capability of associating object detections and localizing objects at the same time, leading to significantly better performance on both the data association and SLAM problems than achieved by considering only one and ignoring imperfections in the other.},
}
```


### Adding a new project

Project webpages should be in their own repositories. You should create a new reposotiry in the `montrealrobotics` organization and under the `Repository Template` you should choose `montrealrobotics/project-page-template`. 

Once your repository is created, go to [`Settings`](https://github.com/montrealrobotics/project-page-template/settings) and then [`Pages`](https://github.com/montrealrobotics/project-page-template/settings/pages) at the bottom. Under "Source" choose the `master` branch and tick the box below where it says "Enforce HTTPS". 

Now clone the repo you created and make sure to include `--recurse-submodules` (in practice you can just make an alias on in your `.zshrc` or whatever so that you always have that flag set when you do git clone, there's no harm in it). 

Your project webpage is another jekyll website. You can follow the same procedure as you did for editing the deploying the main website:

    make install

To get things setup

    make serve

To build and see the website locally, and 

    make deploy

When you are ready to push your changes to the live website. 


Once you are happy with your project website, let's add a reference to it from the main site. To do so, simply add a new `*.md` file into the `_projects` directory in the main website repo. You can use one of the existing ones as a template. 


### Adding a new event

Simply add a new *.md file into the `_events` directory. You can use one of the existing ones as a template. 


### Adding a news item

Simply add a new `*.md` file into the `_posts` directory. 


### Adding a blog post

TODO

Currently the blog posts are news items. Should this change?

### Add an Event

TODO

Should we have events?


### Adding educational material

TODO

Should we have educational material?



