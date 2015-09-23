# .net String comparison

This is the beginning of a cheat sheet comparison of .net String Class and struse.

.net Strings are flexible and easy to use and serve as a good basis for explaining similarities with struse. Struse separates const strings (strref) from build strings (strown or strovl) where the purpose of strref is to read in text and the purpose of strown and strovl is to create text.

strown (string owner) contains the string memory and is really more like .net StringBuilder, strovl (string overlay) has a pointer to a separate block of memory and the size of the available memory.

Here is a small table of features in .net Strings and how those correspond to strref and strown/strovl:

|.net String|strref|strown/strovl|
|------|------|-------------|
|Clone()|operator=|Copy()|
|Compare()|same_str(), same_str_case()|same_str(), same_str_case()|
|Concat()|N/A|append(), format_append(), sprintf_append()|
|Copy()|operator=|Copy()|
|EndsWith()|is_suffix_of(), is_suffix_case_of()|is_suffix_of(), is_suffix_case_of()|
|Equals()|same_str(), etc.|same_str(), etc.|
|Format()|N/A|format(), sprintf()|
|GetHashCode()|fnv1a()|fnv1a()|
|IndexOf()|find(), etc.|find(), etc.|
|IndexOfAny()|find_any_char_of(), etc.|find_any_char_of(), etc.|
|Insert()|N/A|insert()|
|IsNullOrEmpty()|!valid(), empty(), !operator bool()|!valid(), empty(), !operator bool()|
|LastIndexOf()|find_last()|find_last()|
|Remove(n)|=substr(n, get_len())|remove(n, len())|
|Remove(n,m)|=substr(n, m)|remove(n, m)|
|Replace(c,d)|N/A|replace(c,d)|
|Replace(str,str)|N/A|replace(str,str)|
|StartsWith()|is_prefix_of()|is_prefix_of()|
|SubString()|substr()|substr()|
|ToLower()|N/A|to_lower(), etc.|
|ToUpper()|N/A|to_upper(), etc.|
|Trim()|trim_whitespace()|combine whitespace_len() with remove(start, end)|
