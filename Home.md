PACKAGE DOCUMENTATION

package slicelement
    import "."


CONSTANTS

const (
    EPSINON float64 = 0.00001
)

FUNCTIONS

func Contains(data interface{}, element interface{}, tag string) (isExist bool, err error)
    public method，the data whether exists element

TYPES

type Contain struct{}