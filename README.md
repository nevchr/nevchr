# Chris Neville

Computer Science (Honours) co-op student at Carleton University in Ottawa. I build backend services and data tools, with a focus on what happens when a job fails, an input changes, or a test catches something unexpected.

I'm looking for **Summer 2027 software engineering and data engineering co-ops**.

## Selected projects

- **[JobQueue](https://github.com/nevchr/JobQueue)** · *Python, FastAPI, PostgreSQL, Docker*  
  Built a background ZIP export queue that recovers jobs after a worker crashes. The [crash demo](https://github.com/nevchr/JobQueue#run-the-crash-demo) shows a second worker picking up the same job and publishing the ZIP without letting the expired attempt overwrite it.
- **[NYC Taxi Pipeline](https://github.com/nevchr/nyc-taxi-pipeline)** · *Python, SQL, DuckDB*  
  Loaded 9.55 million NYC taxi trips into hourly pickup-zone summaries. The demo rebuilds February without double-counting trips or changing January and March.
- **[Bike Demand Forecaster](https://github.com/nevchr/bike-demand-forecaster)** · *Python, scikit-learn*  
  Forecasted next-hour bike rentals. On 2,089 held-out hours, boosted trees averaged 28.24 rentals/hour of error versus 69.67 for the same-hour-last-week baseline.
- **[Earth Radio](https://github.com/nevchr/Earth-Radio)** · *JavaScript, Web Audio*  
  Co-built an interactive globe that turns patterns in historical NASA imagery into sound. Pick a region and hear how the underlying imagery shapes the station.
- **[Playwright Regression Suite](https://github.com/nevchr/Fly-Gets-a-Software-Job/pull/1)** · *TypeScript, Playwright, GitHub Actions*  
  Ran nine checks across Chromium and Firefox in [hosted CI](https://github.com/nevchr/Fly-Gets-a-Software-Job/actions/runs/46820077358). The demo trace shows an intentionally introduced bug where the API returned one application and the UI displayed zero.

[Portfolio](https://nevchr.com) · [Email](mailto:chris@chrisneville.ca)
