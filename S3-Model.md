- Acquired by API 
+ Entered by user
? NEEDED

```mermaid
classDiagram
  note for E "can be created when PPM is completed\naction range can be manually entered | the item specification range | +- 3 delta PPM mean"

  class ProductionProcess {
   id
   + name
   ? kind [aseptic processing/terminal sterilization]
  }

  class ProductionPhase {
   id
   + name
   + data_source_id
  }

  class MaterialSet {
    id
    + description
  }

  class Material {
    id
    + name
    + code
    ? Category [raw material/finished product …]
    + material_set_id
  }
 
  class ControlPlan {
    id
    - code
    - valid_from
    + state
  }
 
  class ControlPlanItem {
    id
    + critical_process_parameter [yes/no] 
    + state
    + specification_range
    + preliminary_process_monitoring_length <30>
    + limits_reassessment_data_points_count <30>
    + control_plan_id
    + quality_parameter_id
  }

  class TrendingRule {
    id
    description_short
    description 
    data_point_count
  }

  class E {
    id
    + action_range [lower action limit - upper action limit]
    + control_plan_item_id
    + trending_rule_id
  }

  class PreliminaryProcessMonitoringPhases {
    id
    length
    control_plan_item_id
  }
  
  class QualityParameter {
  }



ProductionProcess -- A
A -- ProductionPhase
ProductionPhase -- SubjectMatterExpert

ProductionProcess -- B
B -- Utility

ProductionProcess -- C
C -- EnvironmentalMonitoringPlan

MaterialSet -- Material

ControlPlan -- D
D -- Material

ControlPlan -- ControlPlanItem
ControlPlanItem -- QualityParameter

ControlPlanItem -- E
E -- TrendingRule

ControlPlanItem -- PreliminaryProcessMonitoringPhases
```