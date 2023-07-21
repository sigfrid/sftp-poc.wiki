```mermaid
graph LR
  p0e["S/4HANA  Production (P0E)"]
  t0e["S/4HANA Test (T0E)"]
  q0e["S/4HANA Quality (Q0E)"]
  tp["TIBCO  Production"]
  tt["TIBCO Test"]
  dp(["/sftp/tibco/production*"])
  dt(["/sftp/tibco/test"])
  gp["SAP Gateway Production"]
  gt["SAP Gateway Test"]
  r["Reaction"]
  s3p["Stage Three Production"]
  s3t["Stage Three Test"]

  p0e --> tp
  t0e --> tt
  q0e --> tt
  subgraph "Elmec Cloud"
    p0e
    t0e
    q0e
  end
  subgraph "ACS Dobfar LAN"
    tp
    tt
  end
  tp --> |"sftp tibcouserprod@212.243.149.99"| dp
  tt --> |"sftp tibcousertest@212.243.149.99"| dt
  subgraph "InfoRLife LAN"
    subgraph "INLAB011-22"
      direction RL
      dp --> gp
      dt --> gt
    end
    gp --> r
    subgraph "INLAB05-20"
      r
    end
  end
  subgraph "Exoscale Cloud"
    direction LR
    gp --> s3p
    gt --> s3t
  end
```

&ast; dropbox