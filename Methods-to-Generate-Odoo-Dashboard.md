# Dashboard by Odoo Standard View (Graph view, tree view, pivot view, calendar view, ...)
1. Install "board" module and push it into "depends" list in ```__manifest.py``` file of the target module
2. Create the record of view which define your type and data of chart like the picture below: 
```
 <record id="view_student_pie_chart" model="ir.ui.view">
        <field name="name">pie_chart_gender</field>
        <field name="model">portal.student</field>
        <field name="arch" type="xml">
                <graph string="Gender Distribution" type="pie">
                    <field name="gender" />
                    <field name="id" invisible="1" />
                </graph>
        </field>
    </record>
```

3. Create action of for this view: 
```
<record id="act_student_gender_statistics" model="ir.actions.act_window">
      <field name="name">Gender Distribution</field>
      <field name="res_model">portal.student</field>
      <field name="view_mode">graph</field>
      <field name="view_id" ref="portal_student_management.view_student_pie_chart" />
    </record>
```

4. Create Form view of model __"board"__ and embed your action created above into ```<action>``` tag like the picture below:

***Note:** You can embed any view you want (tree view of any models)

```
<record id="dashboard_student_form_view" model ="ir.ui.view">
      <field name="name">Dashboard Form</field>
      <field name="model">board.board</field>
      <field name="type">form</field>
      <field name="arch" type="xml" > 
        <form string="Dashboard">
          <board style="1-2">
            <column>
              <action string="Gender Distribution" name="%(act_student_gender_statistics)d" />
              <action string="List Students" name="%(student_action)d" />
            </column>
          </board>
        </form>
      </field>
    </record>
<record id="student_dashboard" model ="ir.actions.act_window">
      <field name="name">Dashboard</field>
      <field name="res_model">board.board</field>
      <field name="view_mode">form</field>
      <field name="usage">menu</field>
      <field name="view_id" ref="dashboard_student_form_view" /> 
    </record>
```

5. Connect the form view already generated with the menu. 
```
    <menuitem id="student_dashboard_menu" 
            name="Dashboard" 
            parent="student_mgmt_app" 
            sequence="1" 
            action="student_dashboard"  >
    </menuitem> 
```

6. Finally, the finished view dashboard display as below:
<image src="https://github.com/FUNiX-Tech/Portal/assets/128832701/d2aa28d8-7aff-4d1e-8efc-57aa5ebb93d6" width="800" /> 

***Note:** 
* We can leverage some attributes in <graph> and <field name="domain"... /> to filter and tailor the data as expectation, for example: filter lists of organization follow administration who are responsible to
* If you would like to allow user to move or switch the position of list charts on UI you need to find the video in list references to fix the error about "ID" of chart

### References:
[How To Create a Dashboard In Odoo
](https://www.youtube.com/watch?v=kfffu4Uzo10&t=609s)

[All attributes of graph views and other views in Odoo](https://www.odoo.com/documentation/16.0/developer/reference/backend/views.html#graph)

# Dashboard by Owl Framework
1. Create folder ```static/src/components``` to contain your owl template ```.xml``` and ```.js``` files in the target root module
2. Set up "assets" in ```__manifest.py__```:
<image src="https://github.com/FUNiX-Tech/Portal/assets/128832701/4ed49c46-1b03-4bdf-b0c0-344648deaa52" width="600" /> 

```
"assets": {
        "web.assets_backend": [
            "student_course/static/src/components/*",
        ],
    },
```

3. Create templates (by Odoo Qweb-template) in ```.xml``` file
```
<?xml version="1.0" encoding="UTF-8"?>
<templates xml:space="preserve">
  <t t-name="student_course.JsDashboard" owl="1">
    <div class="shadow-sm border m-2 p-4 bg-white  h-100">
      <div class="d-flex align-items-center justify-content-between">
        <h1 class="text-primary fw-bold"> Test JS Owl Dashboard </h1>
        <div>
          <select class="form-select" t-model ="state.criteria" t-on-change="onChangeCriteria">
            <option value="both">Rank by both</option>
            <option value="student">Rank by Amount of Enrolled Student</option>
            <option value="course">Rank by Amount of Enrolled Coursed</option>
          </select>
        </div>
      </div>
      <div class="row">
        <div class="col-11" >
          <canvas t-ref="chart" />
        </div>
      </div>
    </div>
  </t>
</templates>
```

4. In ```.js``` file we will set up all neccessary connection and method for our data to display it into UI:
 * ```setup() {}``` all attributes and some default events of your class and the orm method of owl.
 * Define some methods off class to use for drawing your chart (use chart.js library). 
 * Finally connect your class with the templates and registry the class as an action in odoo.
```
/** @odoo-module */
import { registry } from "@web/core/registry";
import { loadJS } from "@web/core/assets";
import { useService } from "@web/core/utils/hooks";

const { Component, onWillStart, useRef, onMounted, useState } = owl;

export class JsDashboard extends Component {
  setup() {
    this.chartRef = useRef("chart");
    this.state = useState({
      criteria: "both",
      data_top_5: [],
    });
    this.orm = useService("orm");

    onWillStart(async () => {
      await loadJS(
        "https://cdnjs.cloudflare.com/ajax/libs/Chart.js/4.4.1/chart.umd.min.js"
      );
    });
    onMounted(() => {
      this.getOrgData();
    });
  }
  async getOrgData() {
    const data = await this.orm.searchRead("student_organization", []);
    let list_top_5 = [];
    if (this.state.criteria === "both") {
      list_top_5 = data
        .sort(
          (a, b) =>
            b.student_ids.length +
            b.course_ids.length -
            (a.student_ids.length + a.course_ids.length)
        )
        .slice(0, 5);
    } else if (this.state.criteria === "student") {
      list_top_5 = data
        .sort((a, b) => b.student_ids.length - a.student_ids.length)
        .slice(0, 5);
    } else if (this.state.criteria === "course") {
      list_top_5 = data
        .sort((a, b) => b.course_ids.length - a.course_ids.length)
        .slice(0, 5);
    }
    this.state.data_top_5 = list_top_5;
    this.drawChart();
  }
  drawChart = () => {
    const data = this.state.data_top_5;

    // Destroy the existing chart if it exists
    if (this.chartRef.el && this.chartRef.el.chart) {
      this.chartRef.el.chart.destroy();
    }

    // Create a new Chart instance
    const ctx = this.chartRef.el.getContext("2d");
    const newChart = new Chart(ctx, {
      type: "bar",
      data: {
        labels: data.map((row) => row.name),
        datasets: [
          {
            label: "Number of students",
            data: data.map((row) => row.student_ids.length),
            backgroundColor: "rgba(75, 192, 192, 0.5)", // Thêm màu sắc cho thanh bar
          },
          {
            label: "Number of Courses",
            data: data.map((row) => row.course_ids.length),
            backgroundColor: "rgba(255, 99, 132, 0.5)", // Thêm màu sắc cho thanh bar
          },
        ],
      },
    });

    // Set the chart instance on the canvas element
    this.chartRef.el.chart = newChart;
  };
  onChangeCriteria = () => {
    console.log(this.state.criteria);
    this.getOrgData();
  };
}

JsDashboard.template = "student_course.JsDashboard";
registry.category("actions").add("js_dashboard", JsDashboard);

```


5. Create a record of action in model```ir.actions.client``` and connect this action with the menu to display:
```
<record id="act_js_dashboard" model="ir.actions.client">
      <field name="name">JS Dashboard</field>
      <field name="tag">js_dashboard</field>
  </record>

    <menuitem id="student_dashboard_menu" 
            name="Dashboard2" 
            parent="portal_student_management.student_mgmt_app" 
            sequence="2" 
            action="act_js_dashboard"  >
    </menuitem>
```

6. The final view will display like below:

***Note**: we can filter or tailor data on the query data stage by orm methods of owl get get dataset match to our expectation

<image src="https://github.com/FUNiX-Tech/Portal/assets/128832701/57afa9bc-1710-4aec-850d-25850c6581f2)" width="800" /> 


### References:
[Vietnamese Practising Owl - 1](https://www.youtube.com/watch?v=YzKT06CrYaE)

[Vietnamese Practising Owl - 2](https://www.youtube.com/watch?v=D1IkOXnlnS0)

[Set up to connect odoo with owl template](https://www.youtube.com/watch?v=CJvaY-VGqwk)

[Use owl useService and orm to interact with model and data](https://www.youtube.com/watch?v=I8E9XszUYGY)
