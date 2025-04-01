Here we will highlight the plan for completing the process of migrating SunPy's Generic Map to an NDCube.
Progress on this is currently being documented on [this project board.](https://github.com/orgs/sunpy/projects/3/views/2)

## Current Status of the project.
During a workshop week last year, the initial bulk of this work was completed. Primarily what remains is the completion of 2-3 key components. Secondarily, backwards compatibility and testing.
Pull requests are currently being merged into the `ndcube_map_migration` which will then be released once work is complete.

## Milestones
We are aiming to have migation live by the 7.1.1 release.
This timing means that we would like an initial release before the SunPy community meeting at UCL June '25, however, post the 7.0 release.
The work will be presented at the community and announced as ready for QA.
After the testing phase and we will be aiming to have the migration ready for the 7.1 release on 11/31

## Current in progress pull requests
Unfortunately, enough time had passed that the branches we worked on are now stale, as is the central `ndcube_map_migration` branch we are merging to. 
The first piece of work will be to tidy this branch and return it to a point of coherence with main.

Once this is complete we will move onto communicating with the main stakeholders around where their pull requests are in the development cycle and whether they have any blockers preventing their progress.

Phase III - PRs that are open
* [deprecate superpixel for rebin](https://github.com/sunpy/sunpy/pull/7604)
* [test get_item](https://github.com/sunpy/sunpy/pull/7607)
* [adapt generic map to use NDCube.crop](https://github.com/sunpy/sunpy/pull/7605)

Phase III - ToDo
* Add tests checking cd matrix is handled properly by rebin

Phase IV - In Progress
* [migrate GenericMap to inherit from NDCube](https://github.com/sunpy/sunpy/pull/7547)

Phase iV - ToDo
* Backwards compatibilities (many)
* Decide whether Map-level viz methods should remain as aliases or only exist on `Map.plotter.xxx`
    * deciding at the Community meeting could be a good idea, or a bun fight
* Actually do the migration

