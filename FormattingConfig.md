<pre>template &lt;typename Char&gt;
class LambdaOptions&lt;Char&gt;::FormattingConfig {
public:
	<a href="#lambdaoptionscharformattingconfigformattingconfig-">FormattingConfig</a> ();

public:
	size_t <a href="#size_t-lambdaoptionscharformattingconfigmaxwidth">maxWidth</a>;
	std::vector&lt;String&gt; <a href="#stdvectorstring-lambdaoptionscharformattingconfiggroupfilter">groupFilter</a>;
};</pre>


----
* <h6><code>LambdaOptions&lt;Char&gt;::FormattingConfig::FormattingConfig ()</code></h6>
Creates a `FormattingConfig` object with:
  * `maxWidth = 80`
  * An empty `groupFilter`


----
* <h6><code>size_t LambdaOptions&lt;Char&gt;::FormattingConfig::maxWidth</code></h6>
Determines the maximum width of the output given by [`LambdaOptions<Char>::HelpDescription`](LambdaOptions#string-lambdaoptionscharhelpdescription-formattingconfig-const--config-const). This width may not be honored if too small.


----
* <h6><code>std::vector&lt;String&gt; LambdaOptions&lt;Char&gt;::FormattingConfig::groupFilter</code></h6>
If non-empty, [`LambdaOptions<Char>::HelpDescription`](LambdaOptions#string-lambdaoptionscharhelpdescription-formattingconfig-const--config-const) will only display [`Keyword`s](Keyword) if their `group` member is contained in `groupFilter`.