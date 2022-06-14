Welcome to the CSS-Project wiki!
Anchors
An anchor is a piece of text which marks the beginning and/or the end of a hypertext link.

The text between the opening tag and the closing tag is either the start or destination (or both) of a link. Attributes of the anchor tag are as follows.

HREF
OPTIONAL. If the HREF attribute is present, the anchor is sensitive text: the start of a link. If the reader selects this text, (s)he should be presented with another document whose network address is defined by the value of the HREF attribute . The format of the network address is specified [elsewhere](https://www.w3.org/MarkUp/Addressing/Addressing.html) . This allows for the form HREF="#identifier" to refer to another anchor in the same document. If the anchor is in another document, the attribute is a [relative name](https://www.w3.org/MarkUp/Addressing/Relative.html) , relative to the documents address (or specified [base address](https://www.w3.org/MarkUp/1995-archive/Elements/A.html#11) if any).
@@NOTE:
This refers to the URI specification, which does not cover relative addresses. There is no specification of how to distinguish relative addresses from absolute addresses.
NAME
OPTIONAL. If present, the attribute NAME allows the anchor to be the destination of a link. The value of the attribute is an identifier for the anchor. Identifiers are arbitrary strings but must be unique within the HTML document. Another document can then make a reference explicitly to this anchor by putting the identifier after the address, separated by a [hash sign](https://www.w3.org/MarkUp/Addressing/BNF.html#21) .
@@NOTE:
This feature is representable in SGML as an ID attribute, if we restrict the identifiers to be [SGML names](https://www.w3.org/MarkUp/1995-archive/Text.html#name).
REL
OPTIONAL. An attribute REL may give the relationship (s) described by the hypertext link. The value is a comma-separated list of relationship values. Values and their semantics will be registered by the HTML [registration authority](https://www.w3.org/MarkUp/1995-archive/RegistrationAuthority.html) . The default relationship if none other is given is void. REL should not be present unless HREF is present. See [Relationship values](https://www.w3.org/MarkUp/1995-archive/Relationships.html) , [REV](https://www.w3.org/MarkUp/1995-archive/Elements/A.html#z39) .
REV
OPTIONAL. The same as [REL](https://www.w3.org/MarkUp/1995-archive/Elements/A.html#21) , but the semantics of the link type are in the reverse direction. A link from A to B with REL="X" expresses the same relationship as a link from B to A with REV="X". An anchor may have both REL and REV attributes.
URN
OPTIONAL. If present, this specifies a uniform resource number for the document. See [note](https://www.w3.org/MarkUp/1995-archive/URN.html) .
TITLE
OPTIONAL. This is informational only. If present the value of this field should equal the value of the TITLE of the document whose address is given by the HREF attribute. See[ note](https://www.w3.org/MarkUp/1995-archive/Elements/LinkTitle.html) .
METHODS
OPTIONAL. The value of this field is a string which if present must be a comma separated list of HTTP METHODS supported by the object for public use. See [note](https://www.w3.org/MarkUp/1995-archive/Elements/LinkMethods.html) .
All attributes are optional, although one of NAME and HREF is necessary for the anchor to be useful. See also: [LINK](https://www.w3.org/MarkUp/1995-archive/Elements/LINK.html) .

Example of use:
	See [<A](https://www.w3.org/MarkUp/1995-archive/HTML.dtd.html#z24) HREF="http://www.w3.org/">CERN</A>'s information for
	more details.

	A [<A](https://www.w3.org/MarkUp/1995-archive/HTML.dtd.html#z24) NAME=serious>serious</A> crime is one which is associated
	with imprisonment. 
			...
	The Organization may refuse employment to anyone convicted
	of a [<a](https://www.w3.org/MarkUp/1995-archive/HTML.dtd.html#z24) href="#serious">serious</A> crime.
