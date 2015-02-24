Note: Documentation is still a work in progress, but it is fairly complete.

<pre>namespace lambda_options
{
	class <a href="Options">Options</a>&lt;Char&gt;;
	class <a href="OptionsConfig">OptionsConfig</a>&lt;Char&gt;;
	class <a href="ParseContext">ParseContext</a>&lt;Char&gt;;
	class <a href="Keyword">Keyword</a>&lt;Char&gt;;
	class <a href="FormattingConfig">FormattingConfig</a>&lt;Char&gt;;

	class <a href="Exception">Exception</a>;
	class <a href="IteratorException">IteratorException</a>;
	class <a href="OptionException">OptionException</a>;
	class <a href="ParseFailedException">ParseFailedException</a>;

	enum class <a href="KeywordStyle">KeywordStyle</a>;
	enum class <a href="ParseResult">ParseResult</a>;

	class <a href="ArgsIter">ArgsIter</a>&lt;Char&gt;;
	class <a href="ParseState">ParseState</a>&lt;Char&gt;;

	class <a href="Maybe">Maybe</a>&lt;T&gt;;

	struct <a href="RawParser">RawParser</a>&lt;Char, T&gt;;
	bool <a href="RawParse">RawParse</a>&lt;Char, T&gt; (ParseState&lt;Char&gt; &amp;, void *);
	bool <a href="Parse">Parse</a>&lt;Char, T&gt; (ParseState&lt;Char&gt; &amp;, Maybe&lt;T&gt; &amp;);
}</pre>