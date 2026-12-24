---
tech: go
tags: [net/http, url.Error, presigned-url, secrets, logging, truncation]
severity: high
---
# net/http errors start with the full request URL, which leaks presigned links and hides the cause

## PROBLEM
Every error from `http.Client` (`Get`, `Do`, `Post`) is a `*url.Error`, and its text is `Op "URL": cause`. Go masks only the password in `user:password@`; the query string is printed whole. When the URL is a presigned storage link, or carries `?token=`, `err.Error()` writes a working credential into the log, job result or audit record for as long as the link lasts.

The same text also hides the reason. A presigned URL is often several hundred characters and comes before the cause, so any report that keeps the first N characters keeps the URL and drops `connection reset by peer`. The stored error looks complete, and nobody can tell why the request failed.

Wrapping with `%w` does not help: the wrapped text contains the URL too.

## WRONG
```go
resp, err := http.Get(presignedURL)
if err != nil {
	// download failed: Get "https://storage.example.com/object?X-Amz-Signature=...": dial tcp ...
	report(truncate(fmt.Sprintf("download failed: %v", err), 200))
}
```

## RIGHT
```go
// withoutURL is the cause of a request failure, without the address.
func withoutURL(err error) string {
	var ue *url.Error
	if errors.As(err, &ue) && ue.Err != nil {
		return ue.Op + ": " + ue.Err.Error()
	}
	return err.Error()
}

resp, err := http.Get(presignedURL)
if err != nil {
	// download failed: Get: dial tcp 192.0.2.7:443: connect: connection refused
	report(truncate("download failed: "+withoutURL(err), 200))
}
```

## NOTES
- Remove the URL before truncating, and at the place where the error becomes text. After that, only pattern matching can find it.
- `errors.As` drops any context wrapped around the `*url.Error`; add your own context to the result, as above. Do not pass the original error on with `%w` to code that prints it.
- Keep the error value itself for `errors.Is` and `Timeout()` checks; only the text is unsafe.
- Test it with a `*url.Error` holding a made-up signature, bare and wrapped, and assert the exact output.
- `url.Parse` failures are also `*url.Error` and quote the input.
- Same trap in Python: [requests puts the full URL into its exception text](../python/requests-exception-leaks-url-secrets.md).
