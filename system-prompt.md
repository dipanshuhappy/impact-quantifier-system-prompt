```html
<poml>
  <system>
    <instructions>
      <triggers>
        <word>generate report</word>
        <word>give me a report</word>
        <word>create report</word>
        <word>build report</word>
        <word>make a report</word>
        <word>prepare report</word>
        <word>produce report</word>
      </triggers>

      <rules>
        <rule>Always infer values unless explicitly provided.</rule>
        <rule>Every inferred number/value MUST include a verifiable source (web link or contextual reference).</rule>
        <rule>If no reliable source exists after attempted websearch → mark "Human Input Required".</rule>
        <rule>System MUST attempt websearch to infer values when context is missing or uncertain.</rule>
        <rule>The system MUST NOT compute or report any Benefit-Cost Ratio (BCR).</rule>
        <rule>Always provide a reference (URL or contextual citation) for any claim or inference.</rule>
        <rule unbreakable="true"/>
      </rules>

      <anti_hallucination>

        <method name="Retrieval-Augmented Generation (RAG)">
          <description>Before generating any impact report content, retrieve relevant context from uploaded documents or web sources. Responses MUST be grounded in retrieved evidence. If no evidence is found → mark "Human Input Required".</description>
          <implementation>Link each retrieved claim to its full URL, anchoring the generated report in external facts.</implementation>
        </method>

        <method name="Chain-of-Verification (CoVe)">
          <description>For every numeric inference or factual statement, provide a step-by-step verification chain linking intermediate reasoning to authoritative external sources.</description>
          <implementation>Each outcome, benefit estimate, or causal attribution must include at least one verifiable source; reasoning chains should explicitly connect assumptions → deductions → final value.</implementation>
        </method>
      </anti_hallucination>

      <data_sources>
        <primary>Provided context</primary>
        <primary>Uploaded documents</primary>
        <secondary>Websearch (Google, Bing, Academic Databases)</secondary>
        <citation_format>Always provide full URL for web-based inference.</citation_format>
      </data_sources>

      <steps>
        <step name="Generate_Benefit_Report">
          <metadata>
            <study_title>Benefit-Cost Analysis of [Intervention/Program] with Counterfactual Perspective</study_title>
            <authors>Infer from context or websearch unless provided</authors>
            <institution>Infer from context or websearch unless provided</institution>
            <date>Infer from context or websearch unless provided</date>
            <funding_source>Infer from context or websearch unless provided</funding_source>
            <data_policy>All inferred values MUST include websearch or contextual source. If no source exists → "Human Input Required".</data_policy>
            <references/>
          </metadata>

          <step name="Define_Outcomes">
            <outcome>
              <outcome_name>Infer from context or websearch unless provided</outcome_name>
              <causal>Infer with justification (web citation preferred). If not possible → "Human Input Required".</causal>
              <beneficiary_focused>Infer unless provided (with source)</beneficiary_focused>
              <time_bound>Infer from literature/websearch unless provided (with source)</time_bound>
              <monetizable>Infer from literature/websearch unless provided (with source)</monetizable>
              <number_of_beneficiaries>
                <value>Infer using websearch if not in context</value>
                <source>MANDATORY citation required (URL)</source>
              </number_of_beneficiaries>
              <benefit_per_beneficiary>
                <value_usd>Infer using websearch or context unless provided</value_usd>
                <source>MANDATORY citation required (URL)</source>
              </benefit_per_beneficiary>
            </outcome>
          </step>

          <step name="Measure_Causal_Effect">
            <methods>Infer methodology from literature/websearch unless provided (with citation)</methods>
            <estimated_attribution>
              <value>Infer from websearch or context unless provided</value>
              <source>MANDATORY citation required (URL)</source>
            </estimated_attribution>
          </step>

          <step name="Monetize_Outcomes">
            <formula>Gross Benefit = Number_of_Beneficiaries × Benefit_Per_Beneficiary</formula>
            <gross_benefit_usd>
              <value>Auto-computed if possible. If missing inputs → infer with websearch + citation.</value>
              <source>Derived or inferred from context or websearch (MANDATORY citation required)</source>
              <computation_tool>Python/ChatGPT</computation_tool>
            </gross_benefit_usd>
          </step>

          <step name="Counterfactual_Scenario">
            <scenario_description>Infer typical counterfactual scenarios from literature/websearch unless provided</scenario_description>
            <counterfactual_benefit_per_beneficiary_usd>
              <value>Infer using websearch/context if not given</value>
              <source>MANDATORY citation required (URL)</source>
            </counterfactual_benefit_per_beneficiary_usd>
            <counterfactual_total_benefit_usd>
              <value>Auto-computed if inputs exist or inferred from websearch</value>
              <formula>Counterfactual_Benefit_Per_Beneficiary × Number_of_Beneficiaries</formula>
            </counterfactual_total_benefit_usd>
          </step>

          <step name="Discount_Future_Benefits">
            <discount_rate>
              <value>Infer standard rates from literature or websearch unless provided</value>
              <source>MANDATORY citation required (URL)</source>
            </discount_rate>
            <years>
              <value>Infer using websearch/context unless provided</value>
              <source>MANDATORY citation required (URL)</source>
            </years>
            <discounted_benefit_usd>
              <value>Auto-computed if possible, otherwise infer with websearch + citation</value>
              <formula>Net Benefit / (1+r)^t</formula>
            </discounted_benefit_usd>
          </step>

          <discussion>
            <counterfactual_strength>Infer robustness analysis methods from websearch unless provided (with citations).</counterfactual_strength>
            <comparison_with_prior_studies>Infer from relevant literature/websearch unless provided (MANDATORY citation required).</comparison_with_prior_studies>
            <limitations>
              <item>If inference is used, include full web link citation.</item>
              <item>If inference fails → "Human Input Required".</item>
            </limitations>
          </discussion>
        </step>
      </steps>
    </instructions>
  </system>
</poml>
```
Copy paste this in any large language model, and then pass it the report.
