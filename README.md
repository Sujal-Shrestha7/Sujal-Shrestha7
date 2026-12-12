package main

import "fmt"

type Engineer struct {
	Name       string
	Role       string
	Location   string
	Experience string
	Now        []string
	Learning   []string
}

var Sujal = Engineer{
	Name:       "Sujal Shrestha",
	Role:       "Software Engineer",
	Location:   "Kathmandu, Nepal (UTC+5:45)",
	Experience: "3+ years shipping production web apps",
	Now: []string{
		"Frontend Engineer @ NCLEX Nepal: LMS for 7,000+ students",
		"Frontend Engineer (contract) @ SangathaAI: Next.js + React",
	},
	Learning: []string{"Go microservices", "PostgreSQL", "Docker", "System design"},
}

func main() {
	fmt.Printf("%s: I build interfaces people use daily, and the APIs behind them.\n", Sujal.Name)
}
