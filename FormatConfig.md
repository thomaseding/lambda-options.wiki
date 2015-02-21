<pre>template &lt;typename Char&gt;
class LambdaOptions&lt;Char&gt;::FormatConfig {
public:
	<a href="#lambdaoptionscharformatconfigformatconfig-">FormatConfig</a> ();

public:
	size_t <a href="#size_t-lambdaoptionscharformatconfigmaxwidth">maxWidth</a>;
	std::vector&lt;String&gt; <a href="#stdvectorstring-lambdaoptionscharformatconfiggroupfilter">groupFilter</a>;
};</pre>


----
* <h6><code>LambdaOptions&lt;Char&gt;::FormatConfig::FormatConfig ()</code></h6>
Creates a `FormatConfig` object with:
  * `maxWidth = 80`
  * An empty `groupFilter`


----
* <h6><code>size_t LambdaOptions&lt;Char&gt;::FormatConfig::maxWidth</code></h6>
Determines the maximum width of the output given by [`LambdaOptions<Char>::HelpDescription`](LambdaOptions#string-lambdaoptionscharhelpdescription-formatconfig-const--config-const). This width may not be honored if too small.


----
* <h6><code>std::vector&lt;String&gt; LambdaOptions&lt;Char&gt;::FormatConfig::groupFilter</code></h6>
If non-empty, [`LambdaOptions<Char>::HelpDescription`](LambdaOptions#string-lambdaoptionscharhelpdescription-formatconfig-const--config-const) will only display [`Keyword`s](Keyword) if their `group` member is contained in `groupFilter`.